# rust-infra/tact

⭐ 18 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/rust-infra/tact) · [官网](https://github.com/rust-infra/tact#readme) · 个人维护 · 中文 README

**Rust 编写的终端与桌面 AI 编码 Agent，自托管无账号**

tact 是带终端 UI 和原生桌面应用的 AI 编码 Agent：读取代码库、编辑文件、执行命令、搜索代码，并通过子 Agent 协调任务。运行时自托管，无托管服务与账号，流量仅指向用户配置的模型提供商、MCP 服务器和转写服务。关键机制包括分层上下文压缩、持久化 Goals、任务依赖图、本地 SQLite 用量记录、MCP 插件/技能/hooks 管理，以及经 ACP 适配器供外部客户端调用。源码构建需 Rust 1.99+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多轮 Agent 循环与子 Agent 协调，编辑文件并执行命令
- 分层上下文压缩与本地 SQLite 记录每次调用的 token 用量
- MCP 插件、自定义技能、hooks 与工具宏扩展，命令行管理插件与 MCP 服务器
- 提供终端 TUI 与基于 GPUI 的 macOS/Windows/Linux 桌面应用，支持中英文界面切换

## 适用场景

- 在终端里让 Agent 读取代码库并完成修改任务
- 通过 headless 模式或 ACP 协议把 Agent 接入其他客户端
- 自托管运行编码 Agent，不依赖托管服务与账号

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22: tact is an **AI coding agent with a terminal UI and a native desktop app**. It
> L28: - 🏠 **Self-hosted runtime** — Tact has no hosted service and no account. The
> L31: - 🔓 **MIT licensed** — open source

## 星数曲线

```mermaid
xychart-beta
    title "rust-infra/tact 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-25 17 → 2026-12-24 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f958fae62f37` · [字段定义](../../DATASET.md)*
