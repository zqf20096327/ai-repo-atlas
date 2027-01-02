# laolarou726/Pawsh

⭐ 98 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/laolarou726/Pawsh) · [官网](https://pawsh.larou.io) · 个人维护 · 中文 README

**给开发者/运维的 GPU 加速跨平台终端与一体化远程工作台**

用 Rust + GPUI 构建的 GPU 加速终端模拟器与纯 Rust SSH 客户端，覆盖 macOS/Windows/Linux。核心终端（两层 GPU 文本渲染、shell 集成、命令历史）之外，以 36 个可热开关的模块化插件提供 SSH/SFTP、RDP/VNC 远程桌面、Docker/Podman/Kubernetes 管理、Mosh、串口、tmux、分屏、Runbooks、代码片段等能力。可选的 BYOK AI 助手默认关闭，需用户自带 API key，支持流式输出、MCP 客户端与审批门控的 Agent 模式；关闭全部插件后仍是纯核心终端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个模块化内置插件，可不重启随时开关，支持 --no-plugins 纯核心运行
- 统一侧边栏管理 SSH、SFTP、RDP/VNC、Docker/Podman/Kubernetes、Mosh、串口、tmux 等多种连接
- 可选 BYOK AI 助手：流式对话、MCP 客户端、审批门控 Agent 模式（默认关闭）
- 沙盒化 WASM/Lua 外部插件平台，13 项显式能力审批

## 适用场景

- 在一个终端里统一管理 SSH 主机、容器与远程桌面会话
- 需要 SFTP 传输、端口转发与数据库端口模板的日常运维
- 通过可选 AI 助手在终端内对话并按审批执行 Agent 任务
- 按需精简插件，只保留一个快速原生 GPU 终端

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L5:  A fast, GPU-accelerated terminal and all-in-one remote workspace for macOS, Windows, and Linux.
> L24: - **Modular, Never Bloated** — Need SSH, SFTP 2.0, RDP/VNC remote desktop, Runbooks, History side panel, split pane
> L46: - **Optional BYOK AI Assistant 2.0 (`pawsh.ai`, off by default)** — Real-time pure-Rust SSE/NDJSON streaming across

## 星数曲线

```mermaid
xychart-beta
    title "laolarou726/Pawsh 星数(近 10 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 98
    line [21, 41, 52, 61, 65, 70, 85, 90, 91, 91]
```

2026-12-23 21 → 2027-01-02 91（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `356239f14a77` · [字段定义](../../DATASET.md)*
