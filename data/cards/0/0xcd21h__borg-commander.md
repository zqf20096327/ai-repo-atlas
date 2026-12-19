# 0xcd21h/borg-commander

⭐ 27 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/0xcd21h/borg-commander) · [官网](https://0xcd21h.github.io/borg-commander/) · 个人维护

**双栏文件管理器内嵌 shell，并提供 Claude 代理远程接入**

面向 macOS 与 Linux 的双栏终端文件管理器，延续 Norton/Midnight Commander 的布局与功能键操作，内置用户自己的 bash/zsh/fish 会话。功能覆盖磁盘占用分析、跨文件搜索替换、查看/十六进制查看/编辑、可断点续传的后台复制、进程与网络监控、启动项审计、威胁检测和 Docker 面板。通过配对与加密中继实现无开放端口的远程会话与镜像，并可作为 MCP 服务器让本机的 Claude 操作配对机器，每次变更需用户确认。提供安装脚本、Homebrew 与 Release 二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双栏文件管理 + Ctrl-O 切换内嵌 shell（bash/zsh/fish）
- 磁盘占用分析、进程/网络监控、启动项审计与威胁检测
- 端到端加密中继实现无开放端口的远程控制与屏幕镜像
- MCP 服务器接入本机 Claude，变更前逐项审批

## 适用场景

- 在终端里用功能键和鼠标管理文件、查目录体积
- 从笔记本通过加密中继操作自己的服务器
- 让本机 Claude 在服务器、容器或浏览器终端里协助工作

## 场景标签

 · 领域:系统工具/终端文件管理

## 证据(README 行号)

> L13:  A two-panel file manager with your shell built in.
> L35: access for Claude and other agents into the same two panels.
> L69: - **MCP Server for Claude.** Pair once, and Claude on your computer works on any of your machines through Borg, whi

## 星数曲线

```mermaid
xychart-beta
    title "0xcd21h/borg-commander 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 22 --> 28
    line [23, 24, 25, 26, 27, 27]
```

2026-11-20 23 → 2026-12-19 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `80d965b51186` · [字段定义](../../DATASET.md)*
