# rust-infra/tact

⭐ 18 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rust-infra/tact) · [官网](https://github.com/rust-infra/tact#readme) · 组织维护 · 中文 README

**面向开发者的终端与桌面 AI 编码代理，自托管免账号**

以 Rust 编写的 AI 编码代理，提供终端 TUI 与原生桌面（GPUI）两种形态。多轮 agent 循环中读取代码库、编辑文件、执行命令、搜索代码并协调子代理；上下文压缩（auto-compact/micro-compact）、SQLite 会话持久化与 resume、MEMORY.md 记忆注入、SKILL.md 技能目录、MCP 服务器命令行管理与 hooks 审批机制构成其运行时核心。无托管服务与账号，流量仅指向用户自行配置的模型提供商与 MCP 服务器。安装脚本优先下载预编译二进制，否则需 Rust 1.99+ 从源码构建；桌面版在 Linux 需额外的平台库与 Vulkan 驱动。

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

- 终端 TUI 与原生桌面前端共用同一会话运行时
- 分层上下文压缩（auto-compact 与 micro-compact）
- MCP 服务器/插件/hook 的命令行管理与审批机制
- 会话持久化到 SQLite，可按 ID 或最近会话恢复

## 适用场景

- 在终端里让 agent 读代码库并执行文件编辑与命令
- 通过 MCP 插件扩展 agent 的工具与外部服务
- 从 ACP 客户端（如 T3 Code）接入同一套配置的会话运行时
- 需要本地自托管、无遥测的编码代理环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22: tact is an **AI coding agent with a terminal UI and a native desktop app**. It
> L23: reads your codebase, understands your intent, and executes. It edits files,
> L26: - 🦀 **Written in Rust** — a terminal CLI and native desktop app, with no

## 星数曲线

```mermaid
xychart-beta
    title "rust-infra/tact 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7b8e2663e138` · [字段定义](../../DATASET.md)*
