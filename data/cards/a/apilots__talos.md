# apilots/talos

⭐ 29 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/apilots/talos) · [官网](https://talos.love) · 个人维护 · 中文 README

**Rust 开源 AI agent 运行时：持久化可回放会话，TUI/Web/桌面多入口**

以 Rust 编写的 AI agent 运行时，提供会话/回合生命周期管理、可回放的持久化事件时间线、持久记忆、Skills、MCP 服务器插件、策略与沙箱执行，支持父子子代理协作。产品入口包括终端 TUI、HTTP API/SSE 流式服务器与托管 Web UI、Electron 桌面端以及 Rust/TypeScript SDK。安装脚本支持 Linux AMD64/ARM64 与 Apple silicon Mac；开发环境需 Rust、Cargo、Python 3.11+、Node.js 24 与 pnpm。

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

- 持久化、可回放的事件时间线与结构化错误
- 内置工具、Skills、MCP 插件与沙箱执行
- SDK 契约在 TUI、Web、Desktop 间保持能力对等
- 父子子代理经同一运行时分发路径协作

## 适用场景

- 在终端用 TUI 运行具备记忆与沙箱的 agent
- 自托管 HTTP API 服务器并托管 Web UI
- 基于 SDK 将 agent 能力接入自有应用

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Open-source AI agent runtime in Rust.** Durable, replayable sessions, multiple LLM providers, memory, Skills, MCP,
> L29: - Built-in tools, Skills, MCP server plugins, policy, and sandbox execution
> L31: - SDK-first access and shared domain semantics across Web, Desktop, TUI, and gateways

## 星数曲线

```mermaid
xychart-beta
    title "apilots/talos 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-29"]
    y-axis "stars" 15 --> 30
    line [16, 18, 20, 21, 23, 26, 27, 28, 29, 29]
```

2026-12-02 16 → 2026-12-29 29（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3b1dedff922a` · [字段定义](../../DATASET.md)*
