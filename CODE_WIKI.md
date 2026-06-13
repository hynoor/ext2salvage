# ext2salvage Code Wiki

> 用于从损坏的 ext2 文件系统或意外删除的文件中恢复数据的 Perl 工具。

---

## 1. 项目概述

**项目名称**：ext2salvage

**功能定位**：基于"文件签名扫描 + ext2 块索引解析"的文件恢复工具。当 ext2 文件系统的元数据（超级块、inode、目录项等）被损坏或文件被意外删除时，该工具能够通过以下两种策略恢复出原始数据块，拼合成完整文件：

1. **首选策略（Inode 模式）**：扫描 inode 表寻找起始数据块编号，通过 inode 索引树完整还原文件数据块。
2. **备选策略（强制恢复）**：当 inode 无法定位时，从发现的文件签名起始块开始，按相邻顺序解析间接/双重间接块以拼合数据。

**作者**：Hang Deng (hang.deng2@emc.com) — 2015 年 7 月

**代码语言**：Perl 5

**运行平台**：Linux（依赖 `dumpe2fs` 工具）

---

## 2. 目录结构

```
/workspace
├── README.md           # 用户使用说明（命令行参数、示例、试用步骤）
├── salvage.pl          # 主程序（单文件实现，包含全部业务逻辑）
└── CODE_WIKI.md        # 本 Code Wiki 文档
```

项目仅由一个 Perl 脚本 [salvage.pl](file:///workspace/salvage.pl) 组成，采用单文件、单脚本的工程结构，无外部模块依赖（除 Perl 内置模块及系统命令 `dumpe2fs`）。

---

## 3. 整体架构

### 3.1 高层流程

```
                 ┌─────────────────────────────┐
                 │   命令行参数解析与校验       │
                 │  (-d / -t / -s / -p / -h)   │
                 └──────────────┬──────────────┘
                                │
                 ┌──────────────▼──────────────┐
                 │    打印 Salvage 摘要信息     │
                 └──────────────┬──────────────┘
                                │
      ┌─────────────────────────┼──────────────────────────┐
      │            扫描阶段                                │
      │  ┌──────────────────────────────────────────┐     │
      │  │ scanDisk() —— 按块扫描磁盘首 4 字节        │     │
      │  │ 匹配文件魔法数字（signature code）         │     │
      │  └───────────────────┬──────────────────────┘     │
      │                      │                            │
      │  ┌───────────────────▼──────────────────────┐     │
      │  │ dumpe2fs() —— 解析 dumpe2fs 输出获取      │     │
      │  │  块组信息、inode table 位置              │     │
      │  └───────────────────┬──────────────────────┘     │
      │                      │                            │
      │  ┌───────────────────▼──────────────────────┐     │
      │  │ getInodeBlockIndex() —— 汇总所有 inode    │     │
      │  │  表所在的块编号列表                      │     │
      │  └───────────────────┬──────────────────────┘     │
      └──────────────────────┼────────────────────────────┘
                             │
                 ┌───────────▼────────────┐
                 │  对每个候选起始块循环   │
                 │    (startBlockNum)     │
                 └───────────┬────────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  ▼                  │
          │   scanInodeForBlockIndex()          │
          │   （在 inode 表中搜索起始块号）      │
          └─────────┬──────────────────────────┘
                      │
            ┌─────────┴───────────────────────┐
            │                                 │
    找到 inode                         未找到 inode
            │                                 │
            ▼                                 ▼
 recoverFileByInode()                  forceRecoverFile()
（按 inode 索引树：直接块 → 间      （按相邻块顺序暴力扫描：
  接块 → 双重间接块 → 三重间        12 直接块 + 间接块 +
  接块 读取数据）                     双重间接块）
            │                                 │
            └──────────┬──────────────────────┘
                       ▼
           constructSingleFile() —— 写出恢复文件
                       │
                       ▼
                 打印汇总 / 结束
```

### 3.2 设计思想

1. **"文件头魔法数字"粗筛**：ext2 文件系统中，文件起始数据块的头部往往保留了文件格式自身的魔法数字（如 JPG 的 `FF D8 FF E0`、PDF 的 `25 50 44 46`）。工具通过粗粒度扫描全部数据块，快速得到候选起始块集合。
2. **"inode 表反向搜索"精确定位**：对每一个候选起始块，扫描所有 inode 表的 4 字节字段，试图找到一个 inode，其首个直接块指针恰好等于候选起始块编号。一旦定位，即可按 ext2 的 inode 数据结构（12 直接 + 1 间接 + 1 双重间接 + 1 三重间接）完整还原文件。
3. **"相邻块强制恢复"兜底**：当 inode 元数据已彻底损坏（如超级块被 `dd` 破坏），无法走 inode 路径时，退化为"假设文件数据块在磁盘上相邻"的模式进行拼合。
4. **小端序解析**：ext2 中 32 位块号以 little-endian 存储，工具内部通过 `formatHex` / `formatBlockIndex` 完成字节反转。

---

## 4. 主要模块 / 子例程职责

| 子例程名 | 位置 | 核心职责 |
|---------|------|---------|
| `usage()` | [salvage.pl#L37-L46](file:///workspace/salvage.pl#L37-L46) | 打印帮助信息并退出 |
| `scanDisk()` | [salvage.pl#L134-L179](file:///workspace/salvage.pl#L134-L179) | 按 4KB 块扫描磁盘，匹配文件头魔法数字，返回候选起始块编号哈希 |
| `dumpe2fs()` | [salvage.pl#L355-L382](file:///workspace/salvage.pl#L355-L382) | 调用 `sudo dumpe2fs <disk>` 并解析出各组的 inode table 位置 |
| `getInodeBlockIndex()` | [salvage.pl#L384-L399](file:///workspace/salvage.pl#L384-L399) | 汇总所有 inode 表所在块编号，供后续扫描使用 |
| `scanInodeForBlockIndex()` | [salvage.pl#L401-L439](file:///workspace/salvage.pl#L401-L439) | 对 inode 表中的每个 4 字节字段反向匹配 `startBlock`，返回 inode 内偏移 |
| `recoverFileByInode()` | [salvage.pl#L441-L574](file:///workspace/salvage.pl#L441-L574) | 从 inode 起始位置按 ext2 约定（直接/间接/双重间接/三重间接）完整读取所有数据块 |
| `forceRecoverFile()` | [salvage.pl#L181-L288](file:///workspace/salvage.pl#L181-L288) | 兜底模式：按起始块相邻顺序依次读取 12 直接块 + 间接块 + 双重间接块 |
| `formatBlockIndex()` | [salvage.pl#L304-L324](file:///workspace/salvage.pl#L304-L324) | 把 4KB 块拆成 1024 个 4 字节小端整数，返回块号数组 |
| `formatHex()` | [salvage.pl#L326-L338](file:///workspace/salvage.pl#L326-L338) | 对单个 4 字节数据做小端序反转，返回整数 |
| `constructSingleFile()` | [salvage.pl#L291-L302](file:///workspace/salvage.pl#L291-L302) | 将拼合后的二进制内容写入恢复路径 |
| `msg()` | [salvage.pl#L576-L605](file:///workspace/salvage.pl#L576-L605) | 带时间戳的日志输出（同时打印到 STDOUT 并追加到 `r_log_<timestamp>` 文件） |

---

## 5. 关键全局变量与数据结构

在 [salvage.pl#L15-L35](file:///workspace/salvage.pl#L15-L35) 中定义：

| 变量名 | 类型 | 说明 |
|-------|------|------|
| `%fileTypeMap` | Hash | 文件魔法数字到扩展名的映射表。Key 为小写 HEX 字符串，Value 为扩展名。可扩展（注释标"This hash table is expandable"） |
| `$initTimeStamp` | Scalar | 进程启动时间戳，用于日志文件命名 `r_log_<timestamp>` |
| `$fileNamePrefix` | Scalar | 恢复文件前缀 `"recovered_file_"`，文件名形如 `recovered_file_<blockNum>.<ext>` |
| `$blockSizeInByte` | Scalar | 文件系统块大小，默认 4096；可通过 `-s` 覆盖 |
| `$recoverPath` | Scalar | 恢复输出目录，默认 `./`；可通过 `-p` 覆盖 |
| `@expectCharaCodes` | Array | 根据 `-t` 参数筛选出的、预期要搜索的 HEX 签名列表 |
| `%opts` | Hash | `Getopt::Std` 解析结果（键：`h d t s p`） |
| `$diskPath` | Scalar | 待恢复的磁盘/分区路径，如 `/dev/sdc1` |
| `$fileType` | Scalar | 用户输入的、以逗号分隔的目标文件类型列表 |
| `$buf` | Scalar | 磁盘 I/O 临时缓冲区（在多处用作 sysread 缓冲区） |

### 5.1 文件签名表（%fileTypeMap）

[salvage.pl#L15-L25](file:///workspace/salvage.pl#L15-L25)

| 十六进制签名（Key） | 文件类型（Value） | 备注 |
|-------------------|------------------|------|
| `ffd8ffe0` | jpg | JPEG/JFIF 标准头 |
| `89504e47` | png | PNG 签名 |
| `25504446` | pdf | `%PDF` |
| `4d5a9000` | exe | DOS/PE 可执行 |
| `1f8b08`   | tar.gz | gzip 头（3 字节） |
| `00000018667479706d703432` | mp4 | MP4 ftyp box（12 字节长签名） |
| `49443303` | mp3 | ID3v2 |
| `2e524d46` | rmvb | RealMedia `.RMF` |
| `23696e63` | txt | 以 `#inc` 开头的文本文件（注释中的 C/脚本类文件） |

> 扩展方式：向 `%fileTypeMap` 增加一条目即可；无需修改其他流程。

### 5.2 inode 表数据结构（dumpe2fs 解析产物）

`dumpe2fs()` 返回 `@diskGroups`，其中每个元素是哈希引用：

```perl
{
    id          => <group index>,           # 块组号
    start_block => <起始块号>,               # Group 的起始块
    end_block   => <结束块号>,               # Group 的结束块
    start_inode => <inode table 起始块>,     # inode 表起点
    end_inode   => <inode table 结束块>,     # inode 表终点
    num_inode   => <块数量>,                 # end - start + 1
}
```

`getInodeBlockIndex()` 将上述结构扁平化为一维数组 `@inodeBlockIndexes`（所有 inode 表所占据的块号集合），供 `scanInodeForBlockIndex` 逐块扫描。

---

## 6. 关键类 / 函数详细说明

> 本项目无 OO 类，以下以"关键函数"为粒度说明。

### 6.1 `scanDisk($diskPath, \@fileTypes, $blockSize)`

- **位置**：[salvage.pl#L134-L179](file:///workspace/salvage.pl#L134-L179)
- **输入**：磁盘路径、目标文件签名 HEX 数组引用、块大小
- **输出**：Hash 引用 `{ blockIndex => hexSignature, ... }`
- **算法**：
  1. `sysopen` 磁盘为 `O_RDONLY`，`binmode` 打开。
  2. `sysread` 按 4096 字节逐块读取，每块 `unpack("H*", $buf)` 转为 HEX 字符串。
  3. 对每个目标签名，若 `index($hexBuf, $fileType) == 0`，认为此块起始处是某文件的起点。
  4. 每 5000 块打印一次进度；硬限制扫描到 100000 块后终止（`last`）。
- **注意点**：
  - 固定按 **4096 字节** 为扫描粒度（不依赖 `$blockSize` 参数），这与 `-s` 参数不同。若磁盘实际块大小不是 4KB，扫描结果可能与实际数据块边界错位。
  - 100000 块的硬编码上限意味着扫描区域被限制在 `100000 × 4KB = 400MB` 以内，大数据盘需扩大上限。

### 6.2 `scanInodeForBlockIndex($diskPath, $startBlock, $blockSize, $inodeIndexRef)`

- **位置**：[salvage.pl#L401-L439](file:///workspace/salvage.pl#L401-L439)
- **输入**：磁盘路径、候选起始块号、块大小、inode 块索引数组引用
- **输出**：若找到则返回该字段在磁盘上的字节偏移（即 inode 中首个直接块指针的位置），否则返回 `-1`
- **算法**：
  1. 遍历 `@inodeTableIndexes` 中每个块号 `$idx`。
  2. 在块内部以 4 字节步进，`seek` 到 `$idx*$blockSize + $offset*4` 读取 4 字节。
  3. 用 `formatHex` 转为小端整数与 `$startBlock` 比较，匹配成功后返回该磁盘偏移。
- **性能**：inode 表可能很大（例如 100GB 分区会有数十万 inode），因此该过程是 O(总 inode 表 4 字节字段数)，可能非常慢。

### 6.3 `recoverFileByInode($diskPath, $firstDirectIndex, $blockSize)`

- **位置**：[salvage.pl#L441-L574](file:///workspace/salvage.pl#L441-L574)
- **输入**：磁盘路径、inode 内第一个直接块指针的字节偏移、块大小
- **输出**：文件数据（二进制字符串）
- **数据块遍历顺序**：
  1. 从 `$firstDirectIndex` 起，按 4 字节 × 15 项读取 inode 的块指针表：
     - 前 12 项：直接块 → 直接读取内容。
     - 第 13 项：**间接块**指针 → 读取该块，拆成 1024 个块号 → 逐个读取数据块。
     - 第 14 项：**双重间接块**指针 → 读取该块得到一级指针表，再逐个读一级块得到二级指针表，再逐个读取数据块。
     - 第 15 项：**三重间接块**指针 → 仅保存到变量（函数在此处直接 `return`，未展开三重间接的三级读取，功能未完成）。
  2. 遇到 0 值指针即视为"结束"。
- **限制**：三重间接（大文件 ≥ `(12 + 1024 + 1024²) × blockSize`）未实现。对大多数中小型文件（几百 MB 以内）通常够用。

### 6.4 `forceRecoverFile($dataBlockStart, $blockSizeInByte)`

- **位置**：[salvage.pl#L181-L288](file:///workspace/salvage.pl#L181-L288)
- **输入**：候选起始块号、块大小
- **输出**：文件数据（二进制字符串）
- **算法**：
  1. 连续读取起始块后相邻的 12 个块作为"直接块"。
  2. 第 13 个相邻块被假设为"间接索引块"，拆成 1024 个块号，非零者按块号读出数据。
  3. 若间接索引块恰好被 1024 个非零块号填满，则假设存在"双重间接块"，并认为其紧随最后一个间接块之后（`lastIndirectBlockIndex + 1`）。
  4. 读双重间接块并展开二级数据块。
- **限制**：这是**启发式**算法，高度依赖"文件块连续"这一并不总是成立的假设；恢复结果可能混入其他文件数据，或数据块顺序错乱。

### 6.5 `formatHex($fourBytes)` 与 `formatBlockIndex($block)`

- **位置**：[salvage.pl#L326-L338](file:///workspace/salvage.pl#L326-L338) 与 [salvage.pl#L304-L324](file:///workspace/salvage.pl#L304-L324)
- **作用**：ext2 在 x86/amd64 平台采用小端字节序，4 字节块号存储为 `d c b a`，需要反向拼回 `0xabcd...`。
- **流程**：`dPart . cPart . bPart . aPart` → 加上 `0x` 前缀 → 转回十进制整数。
- 在 `formatBlockIndex` 中对一整个 4KB 数据块循环 1024 次，生成 1024 元素的块号数组。

---

## 7. 依赖关系

### 7.1 Perl 模块

| 模块 | 用途 | 是否 CPAN |
|-----|------|-----------|
| `warnings` | 启用编译器警告 | 内置 |
| `strict` | 强制变量声明 | 内置 |
| `Getopt::Std` | 命令行参数解析（`-h -d -t -s -p`） | 内置 |
| `Fcntl qw(/^O_/ /^SEEK_/)` | 提供 `O_RDONLY` 等常量给 `sysopen` | 内置 |

> **全部依赖均为 Perl 核心模块**，无需额外安装。

### 7.2 外部命令

| 命令 | 调用处 | 用途 |
|-----|-------|------|
| `sudo dumpe2fs <disk>` | [salvage.pl#L355-L382](file:///workspace/salvage.pl#L355-L382) | 从 ext2 超级块与组描述符中解析 inode table 位置 |

说明：脚本在 `dumpe2fs()` 子例程里用反引号 `` `sudo dumpe2fs $disk` `` 执行并抓取输出。这要求当前用户具备 `sudo` 权限，且系统安装了 `e2fsprogs`。

### 7.3 文件系统与内核

- 仅针对 **ext2** 文件系统。ext3 / ext4 的日志 / extent 特性未被识别，但"强制恢复"路径仍可能在 extent 树损坏的情况下发挥作用（不保证）。
- 以**块设备**（`/dev/sdX`、`/dev/loopN`）或**原始镜像文件**（通过 `losetup` 映射）作为输入。
- `sysopen` / `sysread` / `seek` 直接对块设备进行无缓冲 I/O。

---

## 8. 命令行参数与运行方式

### 8.1 用法

来自 [README.md](file:///workspace/README.md)：

```
perl salvage.pl -d disk-path -t file-type -s block-size -p recover-path
```

### 8.2 参数说明

| 参数 | 必需 | 含义 | 默认值 |
|-----|------|------|-------|
| `-h` | 否 | 显示帮助并退出 | — |
| `-d` | 是 | 待恢复磁盘/分区路径（例如 `/dev/sdc1`） | 无 |
| `-t` | 是 | 目标文件类型（逗号分隔，`pdf,mp4,txt`）；值需出现在 `%fileTypeMap` 的 Value 侧 | 无 |
| `-s` | 否 | 文件系统块大小（字节） | `4096` |
| `-p` | 否 | 恢复文件输出目录 | `./` |

### 8.3 示例

```bash
# 从 /dev/sdc1 恢复 PDF / MP4 / TXT 文件，块大小 4KB，输出到 ./refund/
perl salvage.pl -d /dev/sdc1 -t pdf,mp4,txt -s 4096 -p ./refund/
```

> 注意：`README.md` 中给出的演示命令 `perl -d /dev/sdc1 -t ...` 有误（参数位置颠倒），实际应以本示例或脚本内 `usage()` 为准。

### 8.4 试用步骤（README 推荐流程）

1. 准备一个 LUN 或虚拟磁盘（例如 `dd if=/dev/zero of=disk.img bs=1M count=64`）。
2. `mkfs.ext2 disk.img`。
3. `mount -o loop disk.img /mnt/test`。
4. 拷贝若干测试文件进去。
5. 删除测试文件并 `umount`。
6. 使用 `dd` 破坏超级块 / 组描述符以模拟损坏（例如 `dd if=/dev/zero of=disk.img bs=1024 count=2 seek=1`）。
7. 运行 `perl salvage.pl -d disk.img -t pdf,mp4 -p ./refund/`。

### 8.5 输出文件

- 恢复文件：`<recoverPath>/recovered_file_<blockNum>.<ext>`，例如 `./refund/recovered_file_1234.pdf`。
- 运行日志：当前工作目录下 `r_log_<timestamp>`（每次 `msg()` 调用都会追加一行带时间戳的记录）。

---

## 9. 启动流程与执行时序（伪代码）

```
1. 解析命令行: getopts('hd:t:s:p:', \%opts)
2. 若 -h 或缺少 -d / -t ，打印 usage() 并退出
3. 根据 -t 构造 @expectCharaCodes（HEX 签名集合）
4. 打印 Salvage Summary（文件类型、块大小、磁盘路径、输出目录）
5. %startBlockNumHash = scanDisk($diskPath, \@expectCharaCodes, $blockSizeInByte)
6. $diskGroupRef    = dumpe2fs($diskPath)
7. $inodeBlockRef   = getInodeBlockIndex($diskGroupRef)
8. 对每一个候选起始块 $startNum：
   8a. $loc = scanInodeForBlockIndex($diskPath, $startNum, $blockSizeInByte, $inodeBlockRef)
   8b. if $loc != -1:
         $fileData = recoverFileByInode($diskPath, $loc, $blockSizeInByte)
       else:
         $fileData = forceRecoverFile($startNum, $blockSizeInByte)
   8c. constructSingleFile($fileData, "$recoverPath/recovered_file_$startNum.$ext")
9. 打印 "Totally N file(s) have refunded!"，结束
```

---

## 10. 代码结构总览（按行号分区）

| 行号区间 | 内容 |
|---------|------|
| 1–12 | 文件头、版权、use 声明 |
| 15–35 | 全局配置与变量（签名表、默认值） |
| 37–46 | `usage()` 帮助函数 |
| 48–96 | 命令行参数解析、汇总打印 |
| 98–130 | 主流程：扫描 → inode 定位 → 数据恢复 → 写出文件 |
| 134–179 | `scanDisk()` 磁盘签名扫描 |
| 181–288 | `forceRecoverFile()` 强制恢复路径 |
| 291–302 | `constructSingleFile()` 文件写出 |
| 304–338 | `formatBlockIndex()` / `formatHex()` 小端序解析 |
| 340–354 | 被 POD `=begin ... =cut` 注释掉的旧版 `formatBlockIndex` |
| 355–382 | `dumpe2fs()` inode 表定位 |
| 384–399 | `getInodeBlockIndex()` inode 块索引汇总 |
| 401–439 | `scanInodeForBlockIndex()` 反向匹配起始块号 |
| 441–574 | `recoverFileByInode()` 按 inode 完整恢复 |
| 576–605 | `msg()` 日志子例程 |

---

## 11. 已知限制 / 注意事项

1. **固定 4KB 扫描粒度**：`scanDisk()` 内硬编码 `sysread(DISK, $buf, 4096)`，与 `-s` 参数传入的 `$blockSizeInByte` 无关联，非 4KB 块的 ext2 分区需手动修改。
2. **扫描范围硬编码上限 100000 块**：约 400MB，大数据盘需扩大或去掉 `last` 限制（[salvage.pl#L166-L168](file:///workspace/salvage.pl#L166-L168)）。
3. **`txt` 类型识别较弱**：签名 `23696e63` 对应 ASCII `#inc`，只对特定脚本头有效；通用文本文件无法被匹配。
4. **三重间接未实现**：`recoverFileByInode` 读取了 `$tripleIndirectIndex` 但未展开三级指针，对超大文件恢复会截断。
5. **`forceRecoverFile` 是启发式**：在文件块碎片化时可能导致数据错乱或混入无关数据。
6. **使用全局文件句柄 DISK / FH / LOG**：多次 `sysopen(DISK, ...)` 可能在子例程间互相干扰（多个子例程打开同一名字的裸字文件句柄），虽然实际每次都先关闭再打开，但在多线程或复杂调用场景下不安全。
7. **依赖 `sudo dumpe2fs`**：若超级块被彻底破坏，`dumpe2fs` 本身会失败，主流程将回退到仅能执行 `forceRecoverFile`。

---

## 12. 扩展与二次开发建议

- **增加文件类型**：直接在 `%fileTypeMap` 新增 HEX 签名 → 扩展名条目。建议将 12 字节 MP4 签名统一处理为"至少 N 字节"的前缀匹配，而非仅匹配块首起始。
- **让扫描粒度可配置**：将 `scanDisk()` 中硬编码的 4096 改为使用 `$blockSizeInByte` 或新增 `-g`（扫描粒度）参数。
- **解除 100000 块硬限制**：要么改为基于磁盘大小的循环，要么接受一个 `-m max-blocks` 参数。
- **实现三重间接**：在 `recoverFileByInode` 最后 `$tripleIndirectIndex` 分支补全三级指针解析，参考双重间接模式递归即可。
- **改进日志与错误处理**：`msg()` 中每次都 `open/close LOG`，可以改为在启动时打开一次，`END` 块中关闭。
- **增加更多恢复校验**：例如在写出前检查文件头签名、校验 PDF 的 `%%EOF` 尾、MP4 的 `moov` 框是否存在等。

---

## 13. 关键 I/O 与数据流向图

```
  /dev/sdX (ext2 块设备 / 镜像文件)
        │  sysopen + binmode + sysread/seek
        ▼
  ┌────────────────────────────────────────────────────────┐
  │  scanDisk() —— 逐块读取 ─► %startBlockNumHash          │
  │  dumpe2fs() ─► @diskGroups ─► getInodeBlockIndex()    │
  │                    └──► @inodeBlockIndexes             │
  └────────────────────────┬───────────────────────────────┘
                           │ 每一个 candidate block
                ┌──────────┴──────────┐
                ▼                     ▼
      scanInodeForBlockIndex    (不可定位)
                │                     │
                ▼                     ▼
    recoverFileByInode()       forceRecoverFile()
       (直接/间接/双重间接)      (相邻块启发式)
                └──────────┬──────────┘
                           ▼
                constructSingleFile()
                           ▼
         ./refund/recovered_file_<block>.<ext>
         + 日志文件 r_log_<timestamp>
```

---

*本 Code Wiki 基于 [salvage.pl](file:///workspace/salvage.pl) 与 [README.md](file:///workspace/README.md) 源代码静态分析生成。*
