# Linux 系统测试

本目录记录 Linux 平台的系统测试方法，当前聚焦 CPU、内存压力测试与内存故障诊断。重点不是“把机器跑满”，而是用可重复的负载验证散热、供电、内核、内存和整机表现，并留下可比较的测试记录。后续磁盘、文件系统、网络、温度功耗、性能基准和自动化验收继续在本目录扩展。

## 文档导航

| 文档 | 适用场景 |
|------|----------|
| [stress-ng 参数与实战](stress-ng.md) | 在线制造 CPU、虚拟内存、缓存和混合负载，观察稳定性与资源行为 |
| [内存测试：memtester 与 MemTest86+](memory-testing.md) | 在线校验可分配内存，或离线诊断物理内存错误 |

## 先选对工具

| 工具 | 运行环境 | 主要目标 | 能否覆盖全部物理内存 | 典型用途 |
|------|----------|----------|----------------------|----------|
| `stress-ng` | Linux 在线运行 | 制造可控负载，验证系统在压力下是否稳定 | 不能保证 | CPU 满载、温度测试、内存压力、内核路径和混合负载 |
| `memtester` | Linux 在线运行 | 对进程能够分配并锁定的内存执行数据模式校验 | 不能 | 维护窗口内快速检查内存数据一致性 |
| MemTest86+ | 独立启动环境 | 绕过常规操作系统，检查绝大多数可寻址物理内存 | 接近全部，但仍有固件保留区 | DIMM、内存控制器、时序、电压和超频故障定位 |
| Linux `memtest=` | 内核早期启动阶段 | 用若干模式扫描内存并保留发现的坏区 | 依架构和启动布局而定 | 启动期补充检查，不替代 MemTest86+ |

`stress-ng` 的指标适合比较同一测试是否按预期运行，不应直接当作严谨的性能基准。`memtester` 和 MemTest86+ 才包含面向数据完整性的模式测试，但二者覆盖范围不同。

## 风险边界

压力测试会主动放大机器原本存在的问题，可能触发过热降频、服务超时、OOM、内核崩溃、自动重启，甚至暴露供电或硬件故障。执行前至少确认：

- 在维护窗口运行，生产机器先从低并发、短时长和小内存开始。
- 关键数据已有可恢复备份；远程机器准备带外管理、串口或现场恢复手段。
- 不在承载数据库写入、存储重建、业务高峰的节点上直接进行满负载测试。
- 明确温度、功耗、内存余量和业务延迟的停止阈值，并安排人员持续观察。
- 不盲目使用 `stress-ng --aggressive`、`--pathological`，也不对未知物理地址使用 `memtester -p`。
- 笔记本接通可靠电源并保持散热通道畅通；服务器确认风扇、BMC 告警和机房散热正常。

## 测试前建立基线

### 记录硬件与软件环境

```bash
date --iso-8601=seconds
uname -a
lscpu
free -h
swapon --show
numactl --hardware 2>/dev/null
stress-ng --version
memtester --version
```

如果需要形成长期可比记录，还应补充：

- 主板、CPU、DIMM 型号与插槽位置。
- BIOS/UEFI、BMC、内核和微码版本。
- 内存容量、通道、频率、ECC 状态，以及是否启用 XMP/EXPO 或超频。
- 环境温度、散热方案、功耗限制和虚拟化状态。
- 测试命令、开始/结束时间、退出码、内核日志和监控数据。

### 打开独立监控终端

按系统已有工具选择使用，不必全部安装：

```bash
sudo journalctl -kf
```

```bash
watch -n 1 free -h
```

```bash
vmstat 1
```

```bash
mpstat -P ALL 1
```

```bash
watch -n 2 sensors
```

重点观察：

- 内核日志中的 MCE、EDAC、ECC、OOM、soft lockup、I/O error 和 thermal throttling。
- CPU 温度、频率、功耗、负载是否达到目标，是否持续降频。
- `MemAvailable`、swap、major page fault、PSI 和业务延迟是否异常。
- BMC/SEL 中的温度、风扇、供电和 ECC 告警。

## 内存容量怎么选

在线内存测试必须给操作系统和业务留出空间。一个保守的起点是：

```text
测试容量 ≈ MemAvailable - 系统与业务预留量
```

预留量没有适用于所有机器的固定值。空闲测试机可先保留当前 `MemAvailable` 的 20%～30%，并至少预留 2～4 GiB；生产或容器节点应根据工作集和历史峰值留出更大余量。先做小容量短测，再逐步增加。

注意以下差异：

- `free` 列不代表真正可用容量，优先参考 `/proc/meminfo` 中的 `MemAvailable`。
- `memtester` 申请的是进程虚拟地址空间，并尝试通过 `mlock(2)` 锁入内存；权限或锁页限制不足时可能失败。
- `stress-ng --vm-bytes` 是所有 `--vm` worker 合计使用的映射容量，不是每个 worker 的容量。
- swap 活跃时，系统可能仍在运行，但测试已变成内存与存储混合压力，结果含义会改变。

## 推荐测试流程

### 1. 五分钟冒烟测试

先验证命令、监控和停止机制是否正常：

```bash
stress-ng \
  --cpu 0 \
  --cpu-load 80 \
  --cpu-method all \
  --timeout 5m \
  --verify \
  --metrics-brief \
  --status 10 \
  --abort
```

### 2. CPU 稳定性与散热

```bash
stress-ng \
  --cpu 0 \
  --cpu-load 100 \
  --cpu-method matrixprod \
  --timeout 30m \
  --verify \
  --metrics-brief \
  --thermalstat 5 \
  --status 30 \
  --abort
```

`matrixprod` 会形成较重的浮点、缓存和内存访问负载，适合观察温度与持续频率。若当前平台不支持温度统计，删除 `--thermalstat 5`，另用 `sensors` 或 BMC 观察。

### 3. 在线内存模式校验

以下命令仅是示例容量，必须根据机器余量调整：

```bash
sudo memtester 8G 2
```

这表示测试 8 GiB、执行 2 轮。若出现 `Stuck Address` 或任何模式错误，应立即保存输出并转入离线 MemTest86+ 诊断。

### 4. 虚拟内存压力

```bash
stress-ng \
  --vm 2 \
  --vm-bytes 60% \
  --vm-keep \
  --vm-method all \
  --timeout 30m \
  --verify \
  --oom-avoid \
  --metrics-brief \
  --vmstat 5 \
  --abort
```

`60%` 只是维护环境中的起始示例。启用 `--oom-avoid` 会在内存不足时暂缓或避让分配，能降低 OOM 风险，也会改变持续压力强度。

### 5. CPU 与内存混合压力

单项测试稳定后，再检查资源竞争和整机散热：

```bash
stress-ng \
  --cpu 0 \
  --cpu-load 80 \
  --cpu-method matrixprod \
  --vm 2 \
  --vm-bytes 50% \
  --vm-keep \
  --timeout 30m \
  --verify \
  --oom-avoid \
  --metrics-brief \
  --status 30 \
  --abort
```

首次执行可将时长降到 5～10 分钟。确认温度、内存和业务延迟仍有余量后，再延长到目标测试时长。

### 6. 离线硬件诊断

出现以下任一情况时，安排停机并运行 MemTest86+：

- `memtester` 报告任何数据错误。
- 内核出现 MCE、EDAC 或 ECC 错误，或机器在内存压力下崩溃、重启。
- 问题只在冷启动、长时间运行、特定 DIMM 组合或高温下出现。
- 新装、扩容、调整内存时序或更换 CPU/主板后需要验收。

## 保存一次可复现的记录

`stress-ng` 可直接写日志：

```bash
stress-ng \
  --cpu 0 \
  --timeout 30m \
  --verify \
  --metrics-brief \
  --times \
  --timestamp \
  --log-file stress-ng-cpu-2026-08-25.log
```

在 Bash 中保存 `memtester` 输出并保留原始退出码：

```bash
set -o pipefail
sudo memtester 8G 2 2>&1 | tee memtester-2026-08-25.log
memtester_rc=${PIPESTATUS[0]}
printf 'memtester exit code: %s\n' "$memtester_rc"
```

建议每次记录采用如下最小模板：

```text
测试目标：
机器/资产编号：
硬件与固件版本：
内核与工具版本：
完整命令：
起止时间与环境温度：
最高温度/最低持续频率：
内存与 swap 峰值：
退出码：
内核/BMC 告警：
结论与后续动作：
```

## 结果判定

一次基础验收至少应满足：

- 命令退出码为 0，且 `stress-ng --verify`、`memtester` 未报告校验错误。
- 内核日志和 BMC/EDAC/MCE 记录中无新增硬件或内存错误。
- 没有 OOM、内核崩溃、意外重启、进程异常退出或文件系统错误。
- 温度和功耗未越过设备规定范围；若发生降频，已记录阈值和持续时间。
- 测试负载确实达到预期，并持续了计划时长。

“测试通过”只说明该硬件、固件、环境和负载组合在本次时长内未复现错误，不能证明系统永远无故障。间歇性问题需要增加轮数、变换温度、测试 DIMM 组合，并结合 ECC/MCE 记录判断。

## 快速排障

| 现象 | 优先检查 | 下一步 |
|------|----------|--------|
| 温度过高或持续降频 | 散热器、风扇、硅脂、风道、环境温度、功耗限制 | 立即降载或停止，修复散热后重测 |
| 发生 OOM 或大量 swap | 测试容量、`MemAvailable`、业务工作集、容器限制 | 减少 `--vm-bytes`/memtester 容量，必要时隔离测试节点 |
| `memtester` 出错 | 是否锁页成功、是否超频、内核 EDAC/MCE 日志 | 保存输出，恢复默认时序，运行 MemTest86+ |
| MemTest86+ 报错 | DIMM 插槽、通道、CPU 内存控制器、时序/电压、温度 | 恢复默认设置，单条/换槽交叉测试并更换故障部件 |
| `stress-ng` 非 0 退出 | 退出码、首个失败 stressor、内核日志、资源限制 | 缩小为单一 stressor 复现，再检查版本与平台支持 |
| 只有混合压力失败 | PSU、VRM、散热、NUMA、资源争用 | 分离 CPU/内存测试，逐步叠加并记录触发边界 |

## 推荐学习路径

1. 理解 `MemAvailable`、swap、page fault、OOM 和 PSI。
2. 掌握 `stress-ng` 的 worker、时长、验证、指标和停止条件。
3. 使用 `memtester` 完成在线内存快速校验。
4. 使用 MemTest86+ 完成离线多轮测试与 DIMM 交叉定位。
5. 结合 EDAC、MCE、BMC、温度和频率数据建立验收基线。
6. 再扩展到 NUMA、缓存、内存带宽、磁盘和网络压力测试。

## 未来扩展

- 增加 `mcelog`、`rasdaemon`、EDAC、APEI 和 BMC SEL 的硬件错误分析。
- 增加 NUMA 绑核、绑内存与跨节点访问测试。
- 增加 CPU 频率、温度、功耗、节流和能效基线采集。
- 增加 `fio`、磁盘、文件系统、网络吞吐和整机混合测试。
- 增加专用性能基准、测试条件控制和历史结果对比。
- 增加 systemd scope、CGroup 和容器内压力测试的资源边界。
- 增加自动化测试脚本、结构化结果、趋势图和硬件验收清单。

## 参考资料

- [stress-ng 官方仓库与说明](https://github.com/ColinIanKing/stress-ng)
- [stress-ng 官方手册](https://github.com/ColinIanKing/stress-ng/blob/master/stress-ng.1)
- [memtester 手册](https://github.com/jnavila/memtester/blob/master/memtester.8)
- [MemTest86+ 官方网站](https://memtest.org/)
- [MemTest86+ 官方仓库](https://github.com/memtest86plus/memtest86plus)
- [Linux 内核启动参数](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html)

资料核对日期：2026-09-14。实际执行前应使用本机 `工具 --version` 和 `man` 页面确认已安装版本支持的参数。
