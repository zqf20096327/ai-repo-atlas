# srothgan/claude-code-rust

⭐ 295 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/srothgan/claude-code-rust) · [官网](https://srothgan.github.io/claude-code-rust/) · 个人维护

**为 Claude Code 提供原生 Rust 终端界面的前端客户端**

用 Rust 编写的 Claude Code 终端 UI，基于 Ratatui 构建，通过本地桥接调用 Anthropic 官方 Agent SDK 运行会话，账号、模型、工具、文件编辑、权限、MCP 服务器与技能均沿用 Claude Code 本体，仅替换界面层。渲染采用内联方式：完成的消息写入终端 scrollback，仅底部活动区域重绘，从而避免闪烁并保留终端搜索、tmux copy mode 与原生文本选择。需先安装 Claude Code CLI 并保持在 PATH 上；自带预编译二进制与 Bun 运行时，无需 Rust 工具链。项目处于 pre-1.0 阶段，部分功能仍需调用 claude CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内联渲染：会话保留在终端 scrollback，无闪烁，支持终端原生搜索与文本选择
- 通过 Anthropic 官方 Agent SDK 运行，沿用 Claude Code 账号、模型、工具、MCP 与技能
- 安装包自带预编译平台二进制与 Bun 运行时，无需 Rust 工具链
- 提供 /resume、/rewind、/compact、/diff、doctor 诊断等会话与支持工具

## 适用场景

- 在 tmux、SSH 或 Windows Terminal 中使用 Claude Code 并依赖终端自身搜索与复制
- 需要在大输出流式传输时保持滚动位置稳定的 Claude Code 会话
- 偏好键盘驱动、单一原生二进制的终端界面

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: Claude Code Rust (`claude-rs`) is a terminal UI for Claude Code built on Ratatui. It runs your sessions through Ant
> L18: Install the Claude Code CLI and keep `claude` on `PATH`. A few features the Agent SDK does not support yet still ca

## 星数曲线

```mermaid
xychart-beta
    title "srothgan/claude-code-rust 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 279 --> 296
    line [280, 281, 282, 284, 286, 287, 288, 289, 290, 292, 295]
```

2026-11-25 280 → 2026-12-24 295（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `357735f5d711` · [字段定义](../../DATASET.md)*
