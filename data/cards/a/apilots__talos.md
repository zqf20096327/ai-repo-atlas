# apilots/talos

⭐ 29 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/apilots/talos) · [官网](https://talos.love) · 组织维护 · 中文 README

**面向开发者的 Rust AI agent 运行时，支持持久会话与多入口**

以 Rust 编写的开源 AI agent 运行时，提供持久可回放的会话/turn/timeline 生命周期管理、多 LLM 接入、记忆与 Skills、MCP 插件、策略与沙箱执行，以及父子子代理协作。产品入口包括 TUI 命令行、HTTP API 与 Web UI 的 talos-server、Electron 桌面端和 SDK；客户端通过共享 SDK 契约回放持久 Timeline。安装脚本支持 Linux AMD64/ARM64 与 Apple silicon Mac，源码开发需 Rust/Cargo、Python 3.11+、Node.js 24 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久、可回放的会话与 timeline 事件历史
- 模型中立的 agent 执行，支持多个 LLM 提供商
- 内置工具、Skills、MCP 插件与沙箱执行
- 同一运行时提供 TUI、Web、桌面与 SDK 多入口

## 适用场景

- 在终端用 TUI 运行 agent 会话并可回放历史
- 通过 talos-server 的 HTTP API 和 SSE 流托管 Web UI
- 为多 LLM 提供商构建带记忆与 Skills 的 agent 应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Open-source AI agent runtime in Rust.** Durable, replayable sessions, multiple LLM providers, memory, Skills, MCP,
> L25: - Model-neutral agent execution with multiple LLM providers
> L29: - Built-in tools, Skills, MCP server plugins, policy, and sandbox execution

## 星数曲线

```mermaid
xychart-beta
    title "apilots/talos 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 15 --> 30
    line [16, 18, 20, 21, 23, 26, 27, 28, 29, 29]
```

2026-12-02 16 → 2026-12-27 29（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0c0ad111f799` · [字段定义](../../DATASET.md)*
