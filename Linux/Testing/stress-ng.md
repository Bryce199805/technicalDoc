# stress-ng 参数与实战

`stress-ng` 是 Linux/Unix 类系统的综合压力工具，可通过大量 stressor 对 CPU、缓存、虚拟内存、调度器、文件系统、设备和内核接口施加负载。本章聚焦 CPU 与内存，并把“制造负载”“验证计算结果”和“性能基准”三个概念分开。

> `stress-ng` 会让机器变热、资源耗尽或响应变慢。先阅读 [系统测试总览](README.md) 中的风险边界，在维护环境由短到长、由小到大逐步测试。

## 安装与版本确认

Debian/Ubuntu：

```bash
sudo apt update
sudo apt install stress-ng
```

Fedora/RHEL 系发行版在已启用的软件源包含该包时：

```bash
sudo dnf install stress-ng
```

Arch Linux：

```bash
sudo pacman -S stress-ng
```

记录实际版本和本机手册。发行版打包版本往往落后于上游，不同版本的 stressor、方法和输出字段可能不同。

```bash
stress-ng --version
man stress-ng
stress-ng --stressors
stress-ng --cpu-method which
stress-ng --vm-method which
```

## 基本命令模型

```text
stress-ng [全局选项] --<stressor> <worker 数量> [stressor 参数]
```

例如：

```bash
stress-ng --cpu 4 --timeout 10m --verify --metrics-brief
```

这会启动 4 个 CPU worker，运行 10 分钟，对支持验证的方法执行结果检查，并在结束时输出简要指标。

### worker 数量

多数 stressor 后面的 `N` 都表示并发 worker 数量：

| 写法 | 含义 |
|------|------|
| `--cpu 4` | 启动 4 个 CPU worker |
| `--cpu 0` | 按系统已配置 CPU 数量启动 worker，适合整机 CPU 满载 |
| `--cpu 50%` | 按 CPU 数量的百分比选择 worker；具体取整行为以当前版本手册为准 |
| `--cpu -1` | 任意负数都按在线 CPU 数量启动 worker；`-1` 是常见写法 |

worker 数量不等于固定 CPU 使用率。调度、CPU 亲和性、频率策略以及其他负载都会影响实际利用率。

不要把 `--cpu-online N` 理解为“只使用在线 CPU”。它是一个需要特权的 CPU 热插拔 stressor，会反复让 CPU 离线/上线，属于 `--pathological` 范围，错误使用甚至可能导致系统关机。普通 CPU 压力测试不应启用。

## 常用全局参数

### 运行控制

| 参数 | 说明 | 使用建议 |
|------|------|----------|
| `--timeout T`、`-t T` | 每项测试至少运行 T；支持 `s`、`m`、`h`、`d`、`y`，`0` 表示无限，未指定时默认 24 小时 | 始终显式设置，首次测试从 5～10 分钟开始 |
| `--abort` | 任意 stressor 失败时中止其余 stressor | 验收测试建议启用，便于保留首个失败现场 |
| `--dry-run`、`-n` | 只解析参数，不运行测试 | 用于先检查复杂命令；不验证容量和运行时权限 |
| `--settings` | 输出解析后的选项设置 | 保存测试配置或排查参数覆盖时使用 |
| `--seed N` | 指定 64 位随机种子 | 需要重复相同伪随机起点时记录并复用 |
| `--pause T` | 各 stressor 调用之间暂停 T 秒 | 顺序巡检时用于散热恢复或区分各阶段日志 |
| `--taskset LIST` | 将进程限制到 CPU 列表，如 `0,2-3` | 用于 NUMA、核组或隔离 CPU 测试 |
| `--class CLASS` | 为 `--sequential` 过滤类别，如 `cpu`、`memory`、`vm`；单独指定不会启动测试 | 适合按类别巡检；`--class 'vm?'` 可列出该类 stressor |
| `--sequential N` | 依次运行全部 stressor，或运行 `--class` 过滤后的 stressor，每项使用 N 个 worker | 默认每项 60 秒；务必显式设置 `--timeout`，并先审查 stressor 列表 |
| `--parallel N`、`--all N` | 为全部 stressor 各启动 N 个 worker 并行运行 | 会一次叠加大量不同负载，普通 CPU/内存验收不要使用 |

`stress-ng` 的结束动作可能比 `--timeout` 指定值稍晚，因为 worker 需要退出、回收资源并汇总指标。

### 验证与输出

| 参数 | 说明 | 注意点 |
|------|------|--------|
| `--verify` | 对支持验证的 stressor 开启结果一致性检查 | 不是所有 stressor 都可验证，可用 `--verifiable` 查看 |
| `--metrics` | 输出所有 stressor 的运行指标 | 指标中的 bogo operations 不是跨版本、跨方法的标准性能单位 |
| `--metrics-brief` | 只输出有活动或有结果的简要指标 | 日常记录推荐使用 |
| `--times` | 输出用户态、内核态等汇总时间 | 便于判断负载主要消耗在哪一侧 |
| `--status N` | 每 N 秒输出状态 | 长时间测试方便确认仍在运行 |
| `--vmstat N` | 每 N 秒输出虚拟内存和系统状态 | 内存压力测试常用 |
| `--iostat N` | 每 N 秒输出 stress-ng 临时目录所在设备的 I/O 状态 | 判断该设备的存储干扰；不是全盘汇总，Linux 平台可用 |
| `--thermalstat N` | 每 N 秒输出可读取到的温度数据 | 依赖内核传感器接口和权限 |
| `--tz` | 汇总 thermal zone 数据 | 支持情况依平台而定 |
| `--klog-check` | 检查内核日志中的错误 | 通常需要更高权限；不能替代独立保存内核日志 |
| `--log-file FILE` | 将 stress-ng 消息同步复制到文件，不取代标准输出 | 文件名加入机器、场景和日期 |
| `--timestamp` | 为日志消息添加时间戳 | 长时间测试建议启用 |

查看当前版本可验证的 stressor：

```bash
stress-ng --verifiable
```

### OOM 与高风险选项

| 参数 | 作用 | 风险与建议 |
|------|------|------------|
| `--oom-avoid` | 检测到可用内存过低时，让相关 worker 暂停或避免继续分配 | 降低 OOM 风险，但会削弱持续压力 |
| `--oom-avoid-bytes N` | 设置触发 OOM 避让的剩余内存阈值，可使用字节值或百分比 | 指定该项也会启用 OOM 避让；默认值和百分比基准以本机手册为准 |
| `--oomable` | stressor 被 OOM killer 杀死后不再重新拉起 | 适合可接受“因 OOM 结束”的隔离测试，不代表不会影响其他进程 |
| `--no-oom-adjust` | 不调整 stress-ng 的 OOM 分数 | 使用 root 运行时尤其应了解该行为 |
| `--page-in` | 触碰已分配页，将其尽量调入内存 | 会增加实际驻留内存与换页压力 |
| `--aggressive` | 启用更激进的缓存、亲和性、swap 等行为 | 只在隔离测试机、明确理解当前版本行为时使用 |
| `--pathological` | 允许默认排除的病理型 stressor | 可能导致系统严重失去响应，不用于普通验收 |

以 root 运行时，stress-ng 可能获得调整 OOM 行为、调度或硬件接口的能力，风险反而更高。普通 CPU/内存压力优先使用普通用户；只有确实需要特权功能时才提升权限。

## CPU 压力测试

### CPU 参数

| 参数 | 说明 | 备注 |
|------|------|------|
| `--cpu N`、`-c N` | 启动 N 个 CPU worker | `0` 常用于覆盖全机 CPU |
| `--cpu-ops N` | 达到指定 CPU bogo operations 后停止 | 更适合限定工作量；不同方法的 bogo op 不可直接互比 |
| `--cpu-load P`、`-l P` | 目标平均 CPU 负载百分比，范围 0～100 | 只作用于 CPU stressor；实际精度受调度和频率影响 |
| `--cpu-load-slice S` | 控制负载/空闲切片。正数按毫秒，负数按循环次数，`0` 使用随机短切片 | 小切片较平滑，大切片会形成频率和温度周期 |
| `--cpu-method METHOD` | 选择计算方法；`all` 轮换所有可用方法 | 方法集合会随版本和架构变化 |

### 代表性 CPU method

| 方法 | 负载特征 | 适用目标 |
|------|----------|----------|
| `all` | 轮换当前构建支持的 CPU 方法 | 广覆盖的稳定性测试 |
| `matrixprod` | 双精度矩阵乘法，混合使用 FPU、缓存和内存 | 持续发热、频率与整机散热观察 |
| `fft` | 快速傅里叶变换 | 浮点与缓存路径 |
| `int64` | 64 位整数运算 | 整数执行单元 |
| `float` / `double` | 单/双精度浮点运算 | 浮点单元与编译器生成路径 |
| `prime` | 素数相关计算 | 整数和分支负载 |
| `sqrt` | 平方根计算 | 数学运算单元 |
| `bitops` | 位操作 | 整数位运算路径 |

方法是否存在以及实现细节以本机输出为准：

```bash
stress-ng --cpu-method which
```

### CPU 示例

#### 全核快速验收

```bash
stress-ng \
  --cpu 0 \
  --cpu-method all \
  --timeout 10m \
  --verify \
  --metrics-brief \
  --abort
```

#### 持续高热负载

```bash
stress-ng \
  --cpu 0 \
  --cpu-load 100 \
  --cpu-method matrixprod \
  --timeout 1h \
  --verify \
  --thermalstat 5 \
  --metrics-brief \
  --abort
```

#### 模拟非满载业务

```bash
stress-ng \
  --cpu 50% \
  --cpu-load 60 \
  --cpu-load-slice 100 \
  --timeout 30m \
  --metrics-brief
```

目标不是让监控界面恰好稳定在 60.0%。应关注较长时间窗口内的平均利用率、频率、温度和业务响应。

#### 限定到指定 CPU

```bash
stress-ng \
  --taskset 0-3 \
  --cpu 4 \
  --cpu-method all \
  --timeout 15m \
  --verify \
  --metrics-brief
```

这适合测试隔离核或特定 NUMA 节点的 CPU，但要同时验证进程实际亲和性和内存分配位置。

## 内存压力测试

### `vm` stressor 的含义

`--vm` worker 通常会创建虚拟内存映射，写入、读取并按所选方法检查数据。它能够施加内存分配、页错误、缓存、TLB 和内存带宽压力，但有三个边界：

1. 虚拟地址空间大小不等于相同数量的物理页始终驻留。
2. Linux 的 overcommit、回收和 swap 会改变实际覆盖范围。
3. 它不能像离线内存测试那样独占并系统性覆盖全部 RAM。

因此，`--vm --verify` 可用于在线稳定性测试，但不能替代 `memtester` 或 MemTest86+ 的内存故障诊断。

### `vm` 参数

| 参数 | 说明 | 使用建议 |
|------|------|----------|
| `--vm N`、`-m N` | 启动 N 个虚拟内存 worker | 从 1～2 个开始，worker 多不等于覆盖更多物理内存 |
| `--vm-bytes N` | 所有 VM worker 合计映射的容量；支持 `K/M/G` 等后缀和百分比 | 显式设置，并根据 `MemAvailable` 留足余量 |
| `--vm-ops N` | 达到指定 VM bogo operations 后停止 | 可与时间限制二选一或同时使用 |
| `--vm-method METHOD` | 选择访问/校验模式；`all` 轮换可用方法 | 架构相关方法可能不可用 |
| `--vm-keep` | 保留映射并重复写入，而不是每轮重新映射/解除映射 | 更侧重持续访问，减少映射生命周期干扰 |
| `--vm-populate` | 创建映射时预先填充页表/触发页驻留 | 可能迅速增加实际内存和 swap 压力 |
| `--vm-locked` | 使用锁定映射，尽量避免页面被换出 | 受权限和锁页限制影响，容量配置错误会失败 |
| `--vm-flush` | 完整写入后执行缓存刷出操作 | 增加缓存维护开销，平台行为可能不同 |
| `--vm-madvise ADVICE` | 对映射施加 `madvise` 策略，如 `normal`、`random`、`sequential`、`hugepage` | 内核可能把建议视为提示而非保证 |
| `--vm-numa` | 将映射页面分配到随机选择的 NUMA 节点 | 依赖 NUMA 平台支持 |
| `--vm-discontiguous` | 尝试让映射对应的物理页随机分散 | 增加物理页非连续性，但不是固定布局保证 |
| `--vm-hang N` | 在释放映射前等待 N 秒；`0` 可无限等待 | 可能延长退出时间，不用于常规验收 |
| `--vm-nt` | 尝试使用 non-temporal 存储 | 依赖架构和构建支持 |

查看当前构建支持的方法：

```bash
stress-ng --vm-method which
```

### 代表性 VM method

| 方法 | 特征 | 注意点 |
|------|------|--------|
| `all` | 轮换当前版本可用方法 | 覆盖面广、各阶段负载不恒定 |
| `checkerboard` | 写入交错位模式并校验 | 检查相邻位状态相关问题 |
| `flip` | 反转数据位并校验 | 强调位翻转路径 |
| `walk-0a` / `walk-0d` | 让 0 位在地址或数据模式中移动 | 名称与可用性依当前版本 |
| `walk-1a` / `walk-1d` | 让 1 位在地址或数据模式中移动 | 适合模式校验，不等同物理全覆盖 |
| `cache-lines` | 按缓存行访问 | 强调缓存行与内存交互 |
| `cache-stripe` | 条带式缓存访问 | 形成不同局部性模式 |
| `read64` / `write64` | 64 位读取或写入 | 纯写方法未必能够执行完整数据验证 |
| `rowhammer` | 进行面向 DRAM 行切换的访问 | 只是压力模式，不应把“未报错”当作 Rowhammer 安全证明 |
| `zero-one` | 使用全 0/全 1 模式 | 基础位模式覆盖 |

### 内存示例

#### 保守的在线内存压力

```bash
stress-ng \
  --vm 1 \
  --vm-bytes 25% \
  --vm-keep \
  --timeout 10m \
  --verify \
  --oom-avoid \
  --metrics-brief \
  --vmstat 5 \
  --abort
```

#### 维护窗口中的模式覆盖

```bash
stress-ng \
  --vm 2 \
  --vm-bytes 60% \
  --vm-method all \
  --vm-keep \
  --timeout 1h \
  --verify \
  --oom-avoid \
  --metrics-brief \
  --abort
```

#### 观察页预填充和回收行为

```bash
stress-ng \
  --vm 1 \
  --vm-bytes 40% \
  --vm-populate \
  --vm-madvise random \
  --timeout 15m \
  --verify \
  --oom-avoid \
  --vmstat 2 \
  --metrics-brief
```

此场景可能更快触碰物理页，并非更完整的硬件内存测试。应同时观察 page fault、swap、PSI 和 OOM 日志。

## 其他与缓存/内存相关的 stressor

| stressor | 典型作用 | 常见搭配 |
|----------|----------|----------|
| `--cache N` | 对 CPU 缓存施加访问压力 | `--cache-level 1/2/3`、`--timeout` |
| `--matrix N` | 执行矩阵运算；矩阵较小时偏计算，较大时增加缓存/内存压力 | `--matrix-size N` |
| `--memcpy N` | 重复执行内存复制 | 用于内存读写和 libc/架构路径压力 |
| `--memrate N` | 以多种访问宽度读写内存并报告速率 | 可限制目标读/写速率；参数依版本确认 |
| `--stream N` | 类 STREAM 的向量内存访问 | 适合观察内存带宽压力，不是标准化 STREAM 基准替代品 |

例如，使用一个 worker 观察连续内存访问：

```bash
stress-ng \
  --stream 1 \
  --timeout 10m \
  --metrics-brief
```

先查看本机手册对分配规模和指标的说明，避免默认容量与其他内存测试叠加后触发 OOM。

## 混合负载

CPU 和 VM 单项均稳定后再叠加：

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

此命令更接近供电、散热和资源争用的整机压力。若失败，分别只保留 CPU 或 VM stressor，逐步缩小触发条件。

## 如何读懂结果

### metrics 字段

不同版本列名略有差异，常见字段包括：

| 字段 | 含义 | 解读边界 |
|------|------|----------|
| `bogo ops` | stressor 自定义的工作计数 | 不同 stressor、method 或版本之间不可直接比较 |
| `real time` | 墙上时间 | 包含等待、调度和资源竞争 |
| `usr time` | 用户态 CPU 时间 | 多 worker 的合计值可能大于墙上时间 |
| `sys time` | 内核态 CPU 时间 | VM、调度和系统调用密集负载会升高 |
| `bogo ops/s (real time)` | 按墙上时间计算的工作率 | 只适合同版本、同硬件、同参数的趋势比较 |
| `bogo ops/s (usr+sys time)` | 按 CPU 时间计算的工作率 | 同样不是标准性能分数 |
| `CPU used per instance` | 单个实例的平均 CPU 使用情况 | 用于确认 worker 是否真正得到运行时间 |
| `RSS Max` | 观测到的最大常驻集 | 不等于全部映射容量，也不等于物理内存覆盖量 |

如果目标是做可发表或跨平台的 CPU/内存性能基准，应改用有固定工作负载、预热、统计和版本控制的专用 benchmark。`stress-ng` 更适合稳定性、回归和内核压力。

### 退出码

上游手册定义的主要退出状态如下；脚本应按“非 0 即未通过”处理，再根据数值分类：

| 退出码 | 含义 |
|--------|------|
| `0` | 成功完成，未检测到错误 |
| `1` | 命令行、框架或致命资源错误 |
| `2` | 一个或多个 stressor 失败 |
| `3` | stressor 初始化时资源不足或接口不可用，如 `ENOMEM`、`ENOSPC` |
| `4` | stressor 在当前架构或操作系统上未实现 |
| `5` | 收到非预期信号 |
| `6` | stressor 非预期退出或无法获得可靠计时 |
| `7` | bogo operation 指标被判定为不可信，常见诱因包括 worker 被 OOM 杀死 |

若进程被 shell 或外部管理器强制终止，还可能看到 `128 + signal` 形式的 shell 状态，而不是上表中的正常退出码。

### 需要立即关注的输出

- `verify`、checksum、miscompare、unexpected result 等校验失败。
- worker 被 OOM killer、SIGBUS、SIGSEGV 或其他非预期信号终止。
- 温度、MCE、EDAC、ECC、soft lockup、hung task、I/O error 等内核/BMC 告警。
- 实际 worker、负载或运行时长明显低于命令目标。

## 常见问题

### `--cpu-load` 未达到指定百分比

检查 CPU 亲和性、CGroup quota、虚拟机 steal time、频率策略和其他进程。短切片、调度粒度和监控采样周期也会造成读数抖动。延长观察窗口，并用 `mpstat -P ALL 1` 核对各核。

### `--vm-bytes` 很大，但 RSS 没有同样大

映射容量、已触碰页面和当前常驻页不是同一个概念。overcommit、页回收、去重、huge page 和 swap 都可能改变 RSS。若目标是在线数据模式校验，使用 `memtester`；若目标是物理硬件诊断，使用 MemTest86+。

### 一运行就 OOM 或机器失去响应

降低 `--vm-bytes` 和 worker 数，启用 `--oom-avoid`，检查 swap 与容器/CGroup 限制。生产节点不应依赖 OOM killer 作为停止机制。

### 某个方法不存在

发行版版本、CPU 架构、编译选项和内核能力都会影响方法列表。用 `which` 查询当前构建，不要把其他版本的命令直接视为可用。

## 参考资料

- [stress-ng 官方仓库](https://github.com/ColinIanKing/stress-ng)
- [stress-ng 官方手册源文件](https://github.com/ColinIanKing/stress-ng/blob/master/stress-ng.1)

资料核对日期：2026-09-14。上游更新频繁，自动化脚本应固定工具版本，并用本机 `man stress-ng` 复核参数。
