---
title: 备份结构与文件头
order: 1
---

# 备份结构与文件头

## 背景

手机 QQ 在执行「备份聊天记录到电脑」时，会在手机数据目录下生成 `msgbackup` 目录。备份完成后，电脑上看到的是一组**没有扩展名**的文件：

- 文件名通常是 32 位大写十六进制字符串；
- 可以随备份还原回手机，但**电脑端 QQ 无法直接查看**；
- 文件并非标准 SQLite，直接改扩展名后用 SQLite 工具打开会失败。

典型目录形态（以 Android 数据目录为例）：

```text
.../nt_data/msgbackup/
└── <32 位大写 hex 备份批次目录>/
    ├── <32 位大写 hex 文件>
    ├── <32 位大写 hex 文件>
    ├── <32 位大写 hex 文件>-journal   ← 空文件，忽略
    └── <32 位大写 hex 子目录>/
        └── <32 位大写 hex 文件>       ← 可能是随附的独立附件，不一定是数据库
```

一个备份批次目录中会包含**多个**正式数据库文件。它们并非都存消息：通常只有一个是消息主库（包含 `msg_*` / `res_*` / `filecontext` 表），其余是只含 `resfile` 表的附件库。具体数量随备份内容变化，样本中为 1 个主库 + 3 个附件库。

## 两类物理格式

手机备份里的数据库分为两类，外观和加密方式完全不同：

| 类型 | 外观 | 加密范围 | 能否直接打开 |
| --- | --- | --- | --- |
| **正式库** | 1024 字节自定义包装头 + 加密页流 | 所有 8192 字节页逐页 XXTEA | 否 |
| **临时库** | 普通 SQLite 文件 | 仅少量字段（TEA-16 反馈模式） | 能打开，但字段是密文 |

正式库是备份完成后的最终产物；临时库是备份过程中的中间数据库，通常位于 `temp` 目录，不属于已完成的 32 位哈希备份目录。

## 正式库：1024 字节包装头

正式库把标准 SQLite 的每一页（固定 8192 字节）用 XXTEA 加密，再在文件最前面加上 1024 字节自定义头。整体布局：

```text
偏移 0x000 ┌─────────────────────────────┐
           │ 1024 字节包装头              │
偏移 0x400 ├─────────────────────────────┤
           │ XXTEA 加密的 SQLite 第 1 页  │  8192 字节
           │ XXTEA 加密的 SQLite 第 2 页  │  8192 字节
           │ ...                         │
           └─────────────────────────────┘
```

包装头开头的魔数是 `SQLite header 3\0`，注意它**不是**标准 SQLite 的 `SQLite format 3\0`，两者只差几个字节，不要混淆。

包装头的前 0x28 字节布局大致固定：

| 偏移 | 长度 | 内容 |
| --- | --- | --- |
| `0x00` | 16 | ASCII `SQLite header 3\0` |
| `0x10` | 1 | 头大小字段中间字节，样本为 `0x04` |
| `0x11` | 1 | 头大小字段高字节，样本为 `0x00` |
| `0x12` | 1 | 样本为 `0x20` |
| `0x20` | 4 | ASCII `MSG0` |
| `0x24` | 4 | 紧随其后的数据块长度（小端 u32） |
| `0x28` | 变长 | 版本相关：新版 NT protobuf 或旧版 `TD` 头 |

头大小不是按常规小端 u32 读取，常见实现按 `(b[0x10] << 8) | (b[0x11] << 16)` 得到 `1024`；解析时以 `0x28` 到 `0x100` 之前的数据块为准即可。

### 新版 NT 格式：`MSG0` 后为 protobuf

从 `0x28` 开始是一段 protobuf，外层长度为 `0x24` 处的 u32。已观察到的字段：

| 字段号 | wire type | 含义 |
| --- | --- | --- |
| field 2 | length-delimited | `key_meta`：128 个 ASCII 十六进制字符（64 字节数据的 hex 表示） |
| field 3 | length-delimited | `db_version`：版本字符串，样本为 `1` |

样本中 protobuf 的典型编码形态（省略具体值）：

```text
12 80 01  <128 字节 key_meta 的 ASCII 文本>  1a 01 31
│  │  │                                    │  │  └─ '1'
│  │  │                                    │  └──── field 3, 长度 1
│  │  │                                    └─────── field 3
│  │  └──────────────────────────────────────────── length varint = 0x80 0x01 = 128
│  └─────────────────────────────────────────────── field 2, wire type 2（length-delimited）
└────────────────────────────────────────────────── tag：0x12 = (2 << 3) | 2
```

因此 `key_meta` 位于 `0x2b` 开始的 128 个字节。它是**数据库标识 / 换密钥凭证**，不是 SQLCipher/XXTEA 明文密钥，需要通过在线协议换取真正的 16 字节密钥（见[密钥获取](./key)）。

### 旧版 PCQQ TD 格式：`MSG0` 后为 `TD` 头

如果 `0x28` 处的数据以 ASCII `TD` 开头，则是旧版 PCQQ（`Msg3.0.db` 体系）使用的 TD 包装头。它没有 protobuf `key_meta`，但包含一个 `bufSvrSealEnc` 字段用于换取密钥。

TD 头的字段名不是明文，而是 UTF-16LE 编码后再按**长度取反 XOR** 混淆：

| 位置（相对 `0x28`） | 内容 |
| --- | --- |
| `0` | ASCII `TD` |
| `7` | u16 LE：首个字段名长度，样本为 `20` |
| `9` | 长度为 20 的字段名，XOR 后为 `bValidInit` |
| `38` | u16 LE：`bufSvrSealEnc` 字段名长度，样本为 `26` |
| `40` | 长度为 26 的字段名，XOR 后为 `bufSvrSealEnc` |
| `66` | u32 LE：`bufSvrSealEnc` 值长度，固定为 `61` |
| `70` | 61 字节混淆后的 `bufSvrSealEnc` |

混淆规则：

- 字段名（UTF-16LE 字节）：`b[i] = b[i] ^ (0xFF ^ 字段名长度)`；
- `bufSvrSealEnc` 值（61 字节）：每个字节 `b[i] ^= (0xFF ^ 0x3D)`，即 XOR `0xC2`。

解码后的 `bufSvrSealEnc` 有 61 字节，首字节为 `0x03`。它本身是取密钥的密封数据，不是最终数据库密钥（见[密钥获取](./key)）。

## 正式库的加密页流

包装头之后全部是 XXTEA 加密的页：

- 页大小固定 **8192 字节**；
- 每页单独做一次完整的 XXTEA 加密/解密，页与页之间没有链接；
- 加密前后长度相同，没有额外填充（8192 是 4 的倍数）；
- 解密所有页后拼起来就是一个标准 SQLite 文件，页大小同样为 8192。

因为逐页独立，某页解密失败不会污染其他页；但也意味着不能只解一页就来验证整库，仍需要完整解密后再做 SQLite 完整性自检。

## 临时库

临时库没有 1024 字节包装头，也没有 `key_meta` 或 `TD` 头。它本身就是可以正常打开的 SQLite 数据库，只是部分列被单独加密：

| 表 | 被加密的列 | 存储形态 |
| --- | --- | --- |
| `msg` | `chatUin` | 大写十六进制文本（密文的 hex 表示） |
| `msg` | `extensionData`、`extraData` | BLOB |
| `res` | `extraData` | BLOB |

加密算法不是 XXTEA，而是 **TEA-16 反馈模式**；空值保持为空。具体算法见[解密算法](./decrypt#临时库字段-tea-16-反馈模式)。

临时库的典型表结构：

```sql
CREATE TABLE msg(
  _id INTEGER PRIMARY KEY,
  chatType INTEGER,
  chatUin TEXT,
  msgType INTEGER,
  msgTime INTEGER,
  msgSeq INTEGER,
  msgRandom INTEGER,
  extensionData BLOB,
  extraData BLOB
);

CREATE TABLE res(
  _id INTEGER PRIMARY KEY,
  extraData BLOB,
  filePath TEXT,
  fileSize INTEGER,
  msgRandom INTEGER,
  msgSeq INTEGER,
  msgSubType INTEGER,
  msgType INTEGER
);
```

## 如何辨认一份文件

拿到一个无扩展名文件时，按顺序检查：

1. 开头是否为 `SQLite format 3\0`：
   - 若有 `msg` / `res` 表 → 临时库；
   - 若已经是普通表结构 → 可能已经解密过，或不是 `msgbackup` 正式库。
2. 开头是否为 `SQLite header 3\0`：
   - 检查 `0x20` 是否为 `MSG0`、`0x24` 是否为合理的 protobuf 长度；
   - `0x28` 起是否以 `TD` 开头：
     - `TD` → 旧版 PCQQ TD 格式，走 `sso_cryptsvr.0x12c`；
     - 其他（正常是 protobuf）→ 新版 NT 格式，走 `OidbSvcTrpcTcp.0xcde_2`。
3. 以 `-journal` 结尾且大小为 0 的文件是 SQLite 残留日志，不是数据库本体，直接忽略。

> [!TIP]
> 一个备份批次里的多个正式库**各自有独立的 `key_meta`**（或 TD 头），密钥也可能不同。不要假设同一目录下的所有数据库共用一把密钥。
