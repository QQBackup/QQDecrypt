---
title: 四个数据库结构分析
order: 4
---

# 四个数据库结构分析

以下基于一份已解密的手机备份样本。样本中的四个正式库解密后都是标准 SQLite，页大小固定为 8192，日志模式为 `delete`，编码 UTF-8。四个库由 **1 个消息主库 + 3 个附件库**组成。

> 为保护隐私，本文不列出真实账号、群号、文件名哈希、消息内容或密钥。所有编号均为占位示例。

## 四库总览

| 角色 | 识别方式 | 主要表 | 大小量级（样本） |
| --- | --- | --- | --- |
| 消息主库 | 含 `msg_*` 表 | `msg_*`、`res_*`、`filecontext` | 5 MB / 616 页 |
| 附件库 A | 只有 `resfile` 表 | `resfile` | 53 MB / 6505 页，320 条 |
| 附件库 B | 只有 `resfile` 表 | `resfile` | 43 MB / 5247 页，296 条 |
| 附件库 C | 只有 `resfile` 表 | `resfile` | 51 MB / 6205 页，291 条 |

要点：

- **不要按文件名区分角色**，四个文件名都是 32 位大写 hex；应以表结构判断哪个是主库、哪些是附件库。
- 主库与附件库之间**没有 SQLite ATTACH 关系**，是通过 ID 逻辑关联的。
- 一个备份批次中附件库数量不固定；样本中拆成了 3 个，共 907 条 `resfile` 记录，三个库之间的 `resId` 没有重叠。

## 一、消息主库

样本主库包含 4 张会话消息表（2 张群聊、2 张私聊/临时会话，合计约 3 千余条消息）、对应的 4 张资源索引表，以及 `filecontext` 表。

### 1.1 `msg_*`：按会话分表的消息

表名格式：

```text
msg_<类型>_<chatUin>
```

| 前缀 | 类型 | 说明 |
| --- | --- | --- |
| `msg_1_<chatUin>` | 群聊（`chatType = 1`） | `<chatUin>` 为群号 |
| `msg_3_<chatUin>` | 私聊 / 临时会话（`chatType = 3`） | `<chatUin>` 为对方标识 |

每个会话单独一张表，表结构完全一致：

```sql
CREATE TABLE msg_1_<chatUin>(
  _id INTEGER,
  chatType INTEGER,
  chatUin TEXT,
  msgType INTEGER,
  msgTime INTEGER,
  msgSeq INTEGER,
  msgRandom INTEGER,
  extensionData BLOB,
  extraData BLOB,
  PRIMARY KEY (msgTime, msgSeq, msgRandom)
);
CREATE INDEX index_msg_1_<chatUin> ON msg_1_<chatUin>(msgTime);
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `_id` | 表内行号；不是全局消息 ID |
| `chatType` | 会话类型；样本中群聊为 `1`，私聊/临时会话为 `3` |
| `chatUin` | 会话目标文本；样本中存在少量 `'0'` 行 |
| `msgType` | 消息大类，样本中可见 `1`、`2` 等 |
| `msgTime` | Unix 秒级时间戳 |
| `msgSeq` | 会话内序号 |
| `msgRandom` | 随机标识；与 `msgSeq` 一起参与定位 |
| `extensionData` | **protobuf**，包含该条消息的发送者信息、时间、元素列表等主体内容 |
| `extraData` | 样本中全部为 NULL，暂未观察到有效内容 |

注意：

- 主键是 `(msgTime, msgSeq, msgRandom)`，没有给 `_id` 建主键；
- 索引只建在 `msgTime` 上；
- `msgSeq` 在会话内不保证全局唯一，媒体匹配要同时看 `msgSeq` 与 `msgRandom`；
- `extensionData` 是每条消息的核心，字段体系与 NT 消息扩展同源（40900 结构），消息文本、图片、语音、视频、文件等元素都从这里解析。

### 1.2 `res_*`：与会话对应的资源索引

每张消息表对应一张同后缀的资源表：

```text
msg_1_<chatUin>  ↔  res_1_<chatUin>
msg_3_<chatUin>  ↔  res_3_<chatUin>
```

表结构：

```sql
CREATE TABLE res_1_<chatUin>(
  msgSeq INTEGER,
  msgRandom INTEGER,
  msgType INTEGER,
  msgSubType INTEGER,
  filePath TEXT,
  fileSize INTEGER,
  extraData BLOB,
  resinfoId INTEGER
);
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `msgSeq`、`msgRandom` | 与 `msg_*` 中对应消息匹配；同一 `msgSeq` 可能出现多行（如一条消息的缩略图、原图、视频封面），需结合 `msgRandom` |
| `msgType` | 资源的大类；样本中可见 `1`（图片类）、`2`（视频类）、`3`（语音类）、`4`、`5` 等 |
| `msgSubType` | 细分类型；样本中可见 `1`、`3`、`7`、`11`、`12`、`15`、`16`、`17` 等，未完全穷举 |
| `filePath` | 原始 Android 路径，**经过 URL 百分号编码**；例如 `%2Fstorage%2Femulated%2F0%2FAndroid%2F...`，解码后才是 `/storage/emulated/0/Android/...` |
| `fileSize` | 对应附件字节数，可与实际 BLOB 长度对照校验 |
| `extraData` | **以 BLOB 存储的 JSON 文本**，而非二进制 protobuf |
| `resinfoId` | 指向 `filecontext.resId` |

`extraData` 解出的 JSON 常见键（键值形态为字符串或数字）：

```json
{
  "md5": "<32 位 hex>",
  "msgSubType": "3",
  "msgTime": 0,
  "msgType": "1",
  "picElemSubType": 0,
  "selfuin": "<占位>",
  "thumbSize": 0,
  "uuid": "<不透明字符串>"
}
```

样本里并非每张 `res_*` 都有数据，没有媒体的会话表可能为空。

### 1.3 `filecontext`：资源与附件存储的桥

```sql
CREATE TABLE filecontext(
  resId INTEGER,
  md5 TEXT,
  md510 TEXT,
  sha TEXT,
  sha3 TEXT,
  filesize INTEGER,
  ref INTEGER,
  filefloder TEXT,     -- 注意原字段拼写就是 filefloder
  filename TEXT,
  filekey BLOB,
  blockSize INTEGER,
  dbfileResid INTEGER
);
CREATE INDEX index_filecontext
  ON filecontext (resId, md5, md510, sha, sha3, filesize);
```

这是把“业务资源 ID”映射到“实际附件存储位置”的中间表：

| 字段 | 样本观察 |
| --- | --- |
| `resId` | 被 `res_*.resinfoId` 引用 |
| `md5` | 多数行有 32 位小写 hex |
| `md510`、`sha`、`sha3` | 大量为空；样本中 `md510` 少量非空、`sha` 更少、`sha3` 为空 |
| `filesize` | 文件大小，与对应 `resfile` 的 `filedata` 长度一致 |
| `ref` | 样本中为 `1`、`2`、`3`，具体语义尚未确定 |
| `filefloder` | 样本中全部为空串（拼写沿用原表） |
| `filename` | 32 位大写 hex 名称；不是扩展名 |
| `filekey` | 样本中为 NULL |
| `blockSize` | 样本中为 `0` |
| `dbfileResid` | 指向某个附件库 `resfile.resId`；`0` 表示附件不在这几个 SQLite 库里 |

注意两个容易踩的点：

1. 样本中 `filecontext.resId` 与 `dbfileResid` 都是唯一的；非零 `dbfileResid` 集合与三个附件库 `resfile.resId` 的并集一一对应（各 907 条）。实现上仍应把 `dbfileResid` 当作存储 ID，必要时按它去重。
2. **`dbfileResid = 0` 的行**（样本 13 行）对应的附件没有存进 `resfile` 表，而是作为独立文件放在备份目录的子目录中，文件名与 `filecontext.filename` 一致（同样是 32 位大写 hex，且没有扩展名）。这解释了为什么备份目录中还会看到嵌套的 32 位哈希子目录和文件。

### 1.4 主机内关联链

```text
msg_* 表的一行消息
  │ (msgSeq, msgRandom)
  ▼
res_* 表的一行资源索引
  │ resinfoId
  ▼
filecontext.resId
  │ dbfileResid
  ├─ 非 0 ─→ 某个附件库的 resfile.resId → filedata
  └─ 为 0 ─→ 备份目录子文件夹里的独立附件文件（按 filename 查找）
```

消息正文与资源的对应还要结合 `extensionData` 里的元素类型和 `res_*` 的 `msgType` / `msgSubType` 判断，不能只靠 `filePath` 的后缀。

## 二、附件库

三个附件库结构完全相同，都是：

```sql
CREATE TABLE resfile(
  resId INTEGER,
  filedata BLOB
);
CREATE INDEX index_resfile ON resfile(resId);
```

- `resId`：附件 ID，与 `filecontext.dbfileResid` 对应；
- `filedata`：附件原始字节，没有再做一层加密或压缩。

样本观察：

| 附件库 | 记录数 | 合计字节 | `resId` 是否与其他附件库重叠 |
| --- | --- | --- | --- |
| A | 320 | 约 52.7 MB | 否 |
| B | 296 | 约 42.5 MB | 否 |
| C | 291 | 约 50.3 MB | 否 |

`filedata` 通过文件头魔数可识别出多种媒体类型，例如：

- `FF D8 FF` → JPEG
- `89 50 4E 47` → PNG
- `GIF8` → GIF
- `RIFF....WEBP` → WebP
- 以及语音、视频、压缩包等其他附件

样本中大部分为图片，也存在语音、视频、文件类附件；样本单条 BLOB 最大约 3.8 MB。

使用附件库时需要注意：

1. **必须扫描所有附件库**，不能只读某一个；样本中三个库的 `resId` 没有重叠，但一个备份里具体有几个附件库并不固定。
2. **不要假设排序**：`resId` 大小与消息顺序、文件类型都没有稳定关系。
3. **以 `resId` 关联而不是文件名**：`filecontext.filename` 与 `resfile.resId` 是不同编号；独立附件才用 `filename` 找文件。
4. **同一条消息可以对应多条资源**：例如视频同时有封面图和视频本体，图片有缩略图和原图；需要按消息元素类型、`msgType` / `msgSubType` 和文件大小挑选。

## 三、四个库的关系总结

```text
                    ┌─────────────────────────────┐
                    │        消息主库              │
                    │                             │
  msg_1_<群号> ─────┤  extensionData (消息主体)    │
  msg_3_<会话> ─────┤  extraData                     │
       │            │                             │
       │ (msgSeq, msgRandom)                       │
       ▼            │                             │
  res_1_<群号> ─────┤  extraData (JSON BLOB)       │
  res_3_<会话> ─────┤  resinfoId                    │
                    │        │                    │
                    │        ▼                    │
                    │   filecontext               │
                    │     resId / dbfileResid     │
                    └────────┬───────────┬────────┘
                             │           │
               dbfileResid>0 │           │ dbfileResid=0
                             ▼           ▼
                  ┌────────────────┐   备份子目录中的独立文件
                  │ 附件库 A/B/C   │   （文件名 = filename）
                  │ resfile        │
                  │  resId/filedata│
                  └────────────────┘
```

> [!NOTE]
> 临时库不是这四个数据库之一。它使用单张 `msg` / `res` 表保存中间态，字段加密方式也不同；其结构见[备份结构](./structure#临时库)与[解密算法](./decrypt#临时库字段-tea-16-反馈模式)。
