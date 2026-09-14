# Linux

本目录记录 Linux 命令行环境、常用系统操作、CGroup 资源控制和系统测试。网络服务及虚拟化已分别归入 [Network](../Network/README.md) 和 [Virtualization](../Virtualization/README.md)。

## 当前内容

| 主题 | 入口 | 内容 |
|------|------|------|
| CLI Tools | [命令行工具](CLI-Tools/README.md) | Shell、现代命令行工具、终端复用和编辑器 |
| CGroup | [资源控制](CGroup/README.md) | cgroup、systemd Slice、资源限制、观测和生产实践 |
| Testing | [系统测试](Testing/README.md) | stress-ng、memtester、MemTest86+、测试流程和结果判定 |

## 独立文档

| 文档 | 内容 |
|------|------|
| [用户与用户组](User-Group.md) | 用户和组的创建、修改与删除 |
| [su 与 sudo](Root-Permission.md) | 权限提升与环境变量继承 |
| [cron](cron.md) | 定时任务 |
| [systemd unit](systemd-unit.md) | 服务单元配置 |
| [shutdown](shutdown.md) | 关机和重启 |

## 推荐学习路径

1. CLI 与 Shell：建立稳定的终端操作能力。
2. 用户与权限：理解用户组、`su` 和 `sudo`。
3. 任务、服务与系统生命周期：学习 cron、systemd 和关机重启。
4. CGroup 与资源观测：理解资源竞争和隔离。
5. 系统测试：验证 CPU、内存和整机在目标负载下的表现。
6. 再进入网络、虚拟化、容器和 GPU 等专题。

## 未来扩展

- 文件系统层次、挂载、磁盘、LVM、配额和备份恢复。
- 进程、信号、`/proc`、内存、OOM 与系统调用。
- 软件包管理、内核升级、启动流程与故障恢复。
- journal、日志轮转、审计和时间同步。
- PAM、ACL、Capabilities、SELinux/AppArmor 与主机加固。
- Shell 脚本工程化、ShellCheck、错误处理与自动化。
- 性能观测：CPU、内存、IO、网络和 PSI。
