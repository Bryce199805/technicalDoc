# 内存测试：memtester 与 MemTest86+

日常口语中的 “memtest” 可能指多种工具。Linux 在线运行的通常是 `memtester`，从 USB、GRUB 或 PXE 独立启动的通常是 MemTest86+；PassMark MemTest86 又是另一个闭源增值软件。名称相似，但执行环境、覆盖范围和用途不同。

## 工具选择

| 需求 | 首选工具 | 原因 |
|------|----------|------|
| 不停机快速检查一部分内存 | `memtester` | 在 Linux 用户态分配内存并执行数据模式校验 |
| 给内存制造分配、回收、页错误和带宽压力 | `stress-ng --vm` | 能控制并发、映射容量和访问方法 |
| 新机器验收、DIMM 扩容后验收 | MemTest86+ | 独立启动，可访问几乎全部内存 |
| Linux 下已经出现 MCE/ECC/数据错误 | 保存日志后运行 MemTest86+ | 离线多轮测试更适合硬件定位 |
| 启动早期扫描并屏蔽发现的坏区 | Linux 内核 `memtest=N` | 内核启动参数提供的补充检查 |

测试通过只表示在给定环境、参数和时长内没有发现错误；测试失败也不一定只由 DIMM 本体引起，CPU 内存控制器、主板、插槽、供电、温度和时序都在测试路径中。

## memtester

### 工作原理与边界

`memtester` 先通过 `malloc(3)` 申请指定大小的用户态内存，再尝试用 `mlock(3)` 锁住页面，最后在缓冲区中反复写入和比较多种数据模式。

这带来几个重要边界：

- Linux、内核、驱动、其他进程和固件占用的内存不能由它覆盖。
- 单进程地址空间、`RLIMIT_MEMLOCK`、权限、CGroup 和容器限制都会减少可测容量。
- 无法锁页时，页面可能被换出；程序仍可继续，但会更慢且测试有效性明显降低。
- 请求过大可能造成严重 swap、OOM，或在 overcommit 环境中让系统失去响应。
- 它能证明某些数据模式出现了错误，却不能仅凭一个地址准确指出哪条 DIMM 故障。

### 安装与确认版本

Debian/Ubuntu：

```bash
sudo apt update
sudo apt install memtester
```

Fedora/RHEL 系发行版在软件源包含该包时：

```bash
sudo dnf install memtester
```

Arch Linux：

```bash
sudo pacman -S memtester
```

确认实际版本和锁页限制：

```bash
memtester --version
ulimit -l
grep -E 'MemAvailable|SwapFree' /proc/meminfo
```

部分版本的 `--version` 会先打印版本再显示用法，并以非 0 状态结束；版本文本本身仍可用于记录。

### 命令语法

```text
memtester [-p PHYSADDR [-d DEVICE] [-u]] MEMORY[B|K|M|G] [ITERATIONS]
```

| 参数 | 含义 | 说明 |
|------|------|------|
| `MEMORY` | 要申请并测试的容量 | 不带后缀时单位为 MiB；支持 `B`、`K`、`M`、`G`，大小写均可 |
| `ITERATIONS` | 完整测试轮数 | 省略或设为 `0` 时无限循环，日常测试应明确指定 |
| `-p PHYSADDR` | 从十六进制物理地址开始映射并测试 | 必须页对齐，会覆盖目标区域，仅限明确控制该地址的硬件开发场景 |
| `-d DEVICE` | `-p` 模式下要映射的字符设备 | 默认 `/dev/mem`；不能脱离 `-p` 单独使用 |
| `-u` | `-p` 模式打开设备时移除 `O_SYNC` | 属于版本相关的物理映射选项，普通内存测试不要使用 |

`-p` 不是“覆盖更多 RAM”的便捷开关。选错物理地址会改写内核或其他程序正在使用的数据，直接导致崩溃和数据损坏。除非测试软件已经为该区域完成独占保留，否则不要使用。

### 容量选择

先查看 `MemAvailable`，再扣除系统、监控程序和可能增长的工作集：

```bash
free -h
grep -E 'MemTotal|MemAvailable|SwapTotal|SwapFree' /proc/meminfo
```

例如一台测试机当前 `MemAvailable` 为 12 GiB，可先从 6～8 GiB、1 轮开始，而不是直接申请 12 GiB。观察系统无 swap 激增和 OOM 风险后，再增加轮数或容量。

以下命令测试 8 GiB，共 2 轮：

```bash
sudo memtester 8G 2
```

以下命令测试 1024 MiB，共 1 轮：

```bash
sudo memtester 1024M 1
```

在 systemd 服务、容器或受限 shell 中，即使用户为 root，也可能因 `LimitMEMLOCK`、`CAP_IPC_LOCK` 或 CGroup 内存上限而无法锁定页面。应以启动输出中的 `locked` 为准，而不是只看用户 ID。

### 启动输出怎么读

典型开头包含：

```text
want ...MB (... bytes)
got  ...MB (... bytes), trying mlock ...locked.
```

重点检查：

- `want`：请求容量。
- `got`：实际成功申请容量；可能因分配失败略小于请求值。
- `locked`：页面已成功锁定，是期望状态。
- `Trying again, unlocked` 或 `Continuing with unlocked memory`：锁页失败，结果的覆盖稳定性和效率下降，应先解决权限/限制再验收。

每个测试项应显示 `ok`。任何 `FAILURE`、错误地址、期望值与实际值不一致，都按失败处理。

### 测试项目与目标

每轮首先执行不受 test mask 影响的 `Stuck Address`，随后运行数据模式测试。

| 测试组 | 测试项 | 主要目标 |
|--------|--------|----------|
| 地址检查 | Stuck Address | 检查访问位置是否被正确寻址；若失败，后续测试结果不再可靠 |
| 基础固定错误 | Random Value、Compare XOR/SUB/MUL/DIV/OR/AND | 发现长期卡在高位或低位等基础错误 |
| 不稳定位 | Sequential Increment、Solid Bits、Block Sequential | 发现偶发无法保持正确状态的位 |
| 相邻位相关 | Checkerboard、Bit Spread、Bit Flip、Walking Ones、Walking Zeroes | 发现受同一字或相邻字当前值影响的错误 |
| 窄写入 | 8-bit Writes、16-bit Writes | 检查不同写入宽度；仅在构建时启用相应测试的版本中出现 |

### `MEMTESTER_TEST_MASK`

环境变量 `MEMTESTER_TEST_MASK` 是位掩码，用于选择除 `Stuck Address` 之外的测试。可使用十进制、前导 `0` 的八进制或前导 `0x` 的十六进制。

以下是常见 memtester 4.x 源码中的索引。上游明确提醒索引可能随发行版变化，使用前应对照当前版本源码中的 `tests[]`：

| 位索引 | 掩码 | 测试 |
|--------|------|------|
| 0 | `0x00001` | Random Value |
| 1 | `0x00002` | Compare XOR |
| 2 | `0x00004` | Compare SUB |
| 3 | `0x00008` | Compare MUL |
| 4 | `0x00010` | Compare DIV |
| 5 | `0x00020` | Compare OR |
| 6 | `0x00040` | Compare AND |
| 7 | `0x00080` | Sequential Increment |
| 8 | `0x00100` | Solid Bits |
| 9 | `0x00200` | Block Sequential |
| 10 | `0x00400` | Checkerboard |
| 11 | `0x00800` | Bit Spread |
| 12 | `0x01000` | Bit Flip |
| 13 | `0x02000` | Walking Ones |
| 14 | `0x04000` | Walking Zeroes |
| 15 | `0x08000` | 8-bit Writes，可选编译项 |
| 16 | `0x10000` | 16-bit Writes，可选编译项 |

只运行 Walking Ones 与 Walking Zeroes，并仍自动运行 Stuck Address：

```bash
sudo env MEMTESTER_TEST_MASK=0x6000 memtester 4G 1
```

掩码可用于快速复现某一种错误，不宜作为常规验收的默认值；跳过测试会缩短时间，也会降低覆盖能力。

### 退出码

memtester 的错误码采用按位或组合：

| 位值 | 含义 |
|------|------|
| `0x00` | 正常完成，未发现错误 |
| `0x01` | 调用方式错误、申请或锁定内存失败 |
| `0x02` | Stuck Address 测试失败 |
| `0x04` | 其他数据模式测试失败 |

例如十进制 `6` 等于 `0x02 | 0x04`，表示地址测试和其他测试都出现错误。若程序被 OOM killer 或信号强制终止，shell 状态可能不属于以上组合。

直接运行后立即保存退出码：

```bash
sudo memtester 8G 2
memtester_rc=$?
printf 'memtester exit code: %s\n' "$memtester_rc"
```

通过 `tee` 保存时要保留管道左侧命令的状态。在 Bash 中：

```bash
set -o pipefail
sudo memtester 8G 2 2>&1 | tee memtester.log
memtester_rc=${PIPESTATUS[0]}
printf 'memtester exit code: %s\n' "$memtester_rc"
```

### memtester 结果处置

| 结果 | 结论 | 动作 |
|------|------|------|
| 全部 `ok`、退出码 0、成功锁页 | 本次所覆盖容量和时长内未发现错误 | 保存版本、容量、轮数和日志；高置信度验收再做离线测试 |
| 无法 `mlock` | 测试条件不理想，不作为正式通过 | 检查 root、`ulimit -l`、systemd 和容器能力限制 |
| Stuck Address 失败 | 内存子系统或寻址路径存在严重异常 | 停止依赖后续结果，恢复默认时序并离线诊断 |
| 任一模式失败 | 数据完整性异常 | 保存错误地址/模式，检查 EDAC/MCE，运行 MemTest86+ |
| 进程被 OOM 杀死 | 容量规划失败，不等同硬件故障 | 降低测试容量，检查同机业务和内存限制后重测 |

## MemTest86+

### 为什么要离线测试

MemTest86+ 是独立启动的开源内存测试器，不依赖常规 Linux 用户空间，能访问几乎全部系统内存，因此比 `memtester` 更适合硬件验收和故障隔离。它同时经过 CPU、缓存、内存控制器、主板和 DIMM 路径，所以报错并不能自动等同于“某条 DIMM 已损坏”。

截至资料核对日，官方网站发布的稳定版为 8.10（2026-05-16）。新版本会增加硬件兼容和修复，应以 [memtest.org](https://memtest.org/) 的当前稳定版和校验值为准。

MemTest86+ 与 PassMark MemTest86 不是同一项目。本章中的版本、参数和操作只适用于名称带 `+` 的开源 MemTest86+。

### 获取与启动

常见方式：

1. 使用发行版提供的 MemTest86+ 包并从 GRUB 菜单启动。
2. 从官网获取与架构匹配的 ISO，写入独立 USB 后启动。
3. 将官方 binary 通过 GRUB、其他兼容 bootloader 或 PXE 启动。

写 USB 前先核对下载校验值和目标设备：

```bash
sha256sum memtest.iso
lsblk -o NAME,SIZE,MODEL,TRAN,MOUNTPOINTS
```

官方 ISO 需要直接写入整个原始设备，而不是复制到现有文件系统。下面命令会覆盖目标盘分区表和全部数据，必须把 `/dev/sdX` 替换为经过型号、容量和挂载状态确认的 USB 整盘，绝不能填写系统盘或某个挂载中的分区：

```bash
sudo dd if=memtest.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

部分发行版或平台对 GRUB/UEFI 的集成方式不同，优先遵循当前发行版包说明。官方二进制没有 Microsoft 签名；遇到 `Secure Boot Violation` 时，通常需要在固件中临时关闭 Secure Boot，测试完成后再恢复原设置。

### 默认行为与快捷键

启动后若不进入配置，MemTest86+ 会自动运行所有测试并无限循环，直到用户重启或关机。当前上游说明中的快捷键：

| 按键 | 作用 |
|------|------|
| `F1` | 打开配置菜单 |
| `F2` | 切换多核/SMP 使用状态 |
| `Space` | 锁定/恢复错误消息滚动；滚动区满时测试也会暂停 |
| `Enter` | 锁定滚动时单步滚动一条消息 |
| `Esc` | 退出测试并重启 |

配置菜单可选择：

- 执行哪些 test、测试地址范围。
- CPU 模式：并行、顺序或 round robin。
- 使用哪些 CPU core。
- 错误计数、摘要、逐条错误、BadRAM、Linux `memmap` 或 bad page 等报告方式。
- 温度显示和启动跟踪。

默认自动运行先使用单核；开启多核后，默认的 CPU sequencing mode 为并行。多核更快并增加系统整体压力，若结果异常可切换单核/round robin，判断是否与某个 CPU、并发访问或内存控制器压力有关。

### 常用启动参数

这些选项由中间 bootloader 通过命令行传入；直接从某些 ISO 菜单启动时，编辑方式取决于该启动介质。

| 参数 | 作用 | 使用场景 |
|------|------|----------|
| `nosmp` | 禁止解析相关 ACPI 表并禁用多核 | 多核启动异常或单核对照测试 |
| `nobench` | 禁用内建内存 benchmark | 只关注错误检测、缩短初始化 |
| `nobigstatus` | 不显示大型 PASS/FAIL 弹窗 | 串口、受限显示或自动化环境 |
| `nosm` | 禁用 SMBus/SPD 解析、DMI 解码和内存 benchmark | 固件/SMBus 访问导致挂起时 |
| `nospdcrc` | 不检查 SPD checksum/CRC | SPD 读取兼容性排障；不代表忽略内存数据错误 |
| `nomch` | 不轮询内存控制器配置 | 控制器探测导致异常时 |
| `nopause` | 跳过启动时的配置等待 | 无人值守或串口自动化 |
| `keyboard=legacy` | 只用传统键盘接口 | 固件提供 legacy USB 模拟时可减少测试器为 USB 预留的内存 |
| `keyboard=usb` | 只用 MemTest86+ 的 USB 键盘驱动 | legacy 键盘接口不可用时 |
| `keyboard=both` | 同时启用两种键盘接口 | UEFI 下的默认选择之一，兼容性优先 |
| `dark` | 使用黑色背景 | 显示偏好 |
| `screen.mode=1024x768` | 指定 EFI framebuffer 分辨率 | 固件报告的图形模式有问题时 |
| `screen.mode=bios` | 使用 UEFI BIOS 设置的默认分辨率 | 自动选择显示模式不正常时 |
| `screen.rhs-up` / `screen.lhs-up` | 顺/逆时针旋转图形显示 90° | 二合一或竖屏设备 |
| `efidebug` | 显示 EFI framebuffer 信息 | 显示问题诊断 |
| `usbdebug` | USB 键盘探测后暂停 | USB 初始化诊断 |
| `usbinit=1/2/3` | 使用不同的 USB 初始化/复位变通方案 | USB 键盘探测卡住或失败时 |
| `console=ttyS0,115200` | 将交互输出发送到传统串口 | 无显示器服务器；端口和波特率按现场修改 |
| `console=mmio32,0x...` | 使用指定宽度与地址的 MMIO UART | 平台提供 MMIO 串口时 |
| `newline` | 串口显示变化时追加换行 | 日志终端无法正确处理屏幕控制时 |
| `log=ttyS0,115200` | 输出机器可解析的逐事件串口日志 | 无人值守采集；与 `console=` 互斥，`log` 优先 |
| `maxpasses=N` | 完成 N 个 pass 后记录完成事件并重启 | 仅在 `log=` 模式生效；`0` 为无限 |
| `testlist=0,1,...` | 只启用指定编号的 test | 复现特定测试；编号以当前版本界面/README 为准 |
| `ecc` | 启用 ECC polling | 平台支持时同步观察纠错事件 |

示例 bootloader 参数：

```text
nosmp nopause console=ttyS0,115200
```

无人值守串口记录并在 4 个 pass 后结束：

```text
nopause log=ttyS0,115200 maxpasses=4 ecc
```

### pass、时长与通过标准

一个 pass 表示所有当前启用的测试各完成一次。上游说明认为单个 pass 通常能发现除少数隐蔽问题之外的大部分错误，但怀疑间歇性故障时应延长测试。

可采用以下工程分级，具体时长受内存容量、CPU 和版本影响：

| 目标 | 建议 |
|------|------|
| 快速筛查 | 至少 1 个完整 pass |
| 新装/扩容后的常规验收 | 4 个完整 pass 或整夜运行，二者取更严格者 |
| 间歇性崩溃、ECC 告警、高温相关问题 | 8 个以上 pass 或 12～24 小时，并在不同温度/配置下重复 |
| 超频/XMP/EXPO 稳定性 | 默认 JEDEC 设置和目标设置分别测试，保留对照结果 |

轮数是实践建议，不是“零故障证明”。任意一个有效错误都应判定失败；不能用“错误很少”作为继续投产的理由。

### 错误字段

逐条错误模式通常会显示：

| 字段 | 含义 |
|------|------|
| `pCPU` | 检出错误的物理 CPU core |
| `Pass` | 出错的 pass 编号 |
| `Test` | 出错的具体测试编号 |
| `Failing Address` | 发生不一致的内存地址 |
| `Expected` | 应读到的数据模式 |
| `Found` | 实际读到的数据 |
| `Err Bits` | 错误位掩码；部分构建/模式显示 |

记录错误地址是否固定、错误位是否固定、出现在哪个 test/pass、温度和 DIMM 组合。照片仅作备份，服务器优先使用串口 `log=` 获得可解析记录。

### 发现错误后的定位顺序

1. 保存完整错误信息和当前 BIOS、频率、时序、电压、DIMM 插槽布局。
2. 关闭超频、XMP/EXPO 和手工时序，恢复主板默认/JEDEC 设置后重测。
3. 断电后重新安装 DIMM，检查金手指、灰尘、插槽、主板弯曲和 CPU 插座接触。
4. 若有多条 DIMM，单条、单通道、换槽交叉测试，并记录每一种组合。
5. 若错误跟随 DIMM 移动，优先怀疑该 DIMM；若错误固定在插槽/通道，检查主板、CPU 插座和内存控制器。
6. 检查 BIOS/UEFI 更新、内存 QVL、混插兼容性、供电和温度。
7. 对 ECC 服务器结合 EDAC、MCE、BMC SEL 和厂商诊断，不只依赖屏幕地址映射 DIMM。
8. 更换或维修后，用相同参数重新完成验收。

MemTest86+ 也会间接测试 CPU、缓存和主板。测试器崩溃、整机重启或大量连续地址异常时，应把 CPU、供电、固件和主板一并纳入排查，而不是直接购买内存。

## Linux 内核 `memtest=N`

Linux 内核在支持的架构上提供 `memtest=<整数>` 启动参数：

- `0` 为禁用，也是默认值。
- 正整数表示执行的测试 pass 数；每个 pass 使用不同模式填充并验证内存。
- 检出的坏区会被保留，避免内核继续分配。
- 支持架构与实现会随内核版本变化，应查询当前内核参数文档和启动日志。

查看当前启动参数：

```bash
cat /proc/cmdline
```

它适合启动早期的补充扫描和坏区规避，但覆盖模式、交互诊断和长时间测试能力都不同于 MemTest86+，不能作为离线完整验收的替代品。发现坏内存后，长期可靠的做法仍是定位并更换故障硬件，而不是只依赖保留坏区。

## 参考资料

- [memtester 用户手册](https://github.com/jnavila/memtester/blob/master/memtester.8)
- [memtester 测试项目说明](https://github.com/jnavila/memtester/blob/master/README.tests)
- [memtester 4.x 测试索引源码](https://github.com/jnavila/memtester/blob/master/memtester.c)
- [MemTest86+ 官方网站与下载](https://memtest.org/)
- [MemTest86+ 官方 README](https://github.com/memtest86plus/memtest86plus/blob/main/README.md)
- [Linux 内核启动参数文档](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html)

资料核对日期：2026-09-14。测试前务必记录本机工具版本，并以当前版本内置帮助、手册和源码为准。
