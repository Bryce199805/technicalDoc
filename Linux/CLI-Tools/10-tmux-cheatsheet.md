# tmux 快速查阅

默认前缀为 `Ctrl+b`。表中“前缀 + c”表示按 `Ctrl+b`、松开、再按 `c`。这里列的是默认绑定；自定义配置后用 `前缀 + ?` 或 `tmux list-keys -N` 核对。第一次使用请先看 [tmux 入门与场景](10-tmux.md)。

## 普通 Shell 中的命令

| 想做什么 | 命令 |
|----------|------|
| 创建命名会话 | `tmux new -s dev` |
| 有则接入，无则创建 | `tmux new -A -s dev` |
| 列出会话 | `tmux ls` |
| 接入会话 | `tmux attach -t dev` |
| 接入并断开其他客户端 | `tmux attach -d -t dev` |
| 重命名会话 | `tmux rename-session -t dev work` |
| 删除指定会话 | `tmux kill-session -t dev`，会终止其中程序 |
| 重载配置 | `tmux source-file ~/.tmux.conf` |
| 查看版本／手册 | `tmux -V`／`man tmux` |

## tmux 内的快捷键

| 想做什么 | 按键 |
|----------|------|
| 分离当前会话 | `前缀 + d` |
| 选择会话／窗口 | `前缀 + s`／`前缀 + w` |
| 新建窗口 | `前缀 + c` |
| 切换窗口 | `前缀 + n`／`前缀 + p`；或 `前缀 + 0`～`9` |
| 重命名当前窗口 | `前缀 + ,` |
| 左右／上下分屏 | `前缀 + %`／`前缀 + "` |
| 切换面板 | `前缀 + 方向键` |
| 显示面板编号 | `前缀 + q`，随后按编号 |
| 放大／还原面板 | `前缀 + z` |
| 查看历史、开始复制 | `前缀 + [` |
| 粘贴 tmux 缓冲区 | `前缀 + ]` |
| 命令提示符 | `前缀 + :` |
| 查看快捷键 | `前缀 + ?` |
| 关闭面板／窗口 | `前缀 + x`／`前缀 + &`，会终止其中程序 |

复制模式：vi 键位用 `Space` 开始选择、`Enter` 复制；Emacs 键位用 `Ctrl+Space` 开始选择、`Alt+w` 复制；`q` 退出。tmux 缓冲区与系统剪贴板分开。

## 最容易混淆的操作

| 操作 | 结果 |
|------|------|
| `前缀 + d` | 仅断开当前终端；会话中的程序通常继续运行 |
| `exit` / `Ctrl+d` | 退出当前面板的 Shell；最后一个面板退出后会话可能结束 |
| `tmux kill-session -t dev` | 删除 `dev` 会话并终止其中程序 |
| 关闭 SSH 终端 | 通常只断开客户端；主机重启或 tmux 服务器退出则不会保留会话 |

参考：[tmux 官方入门](https://github.com/tmux/tmux/wiki/Getting-Started)、[tmux 手册](https://man.openbsd.org/tmux.1)。
