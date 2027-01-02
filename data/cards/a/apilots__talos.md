# apilots/talos

⭐ 29 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/apilots/talos) · [官网](https://talos.love) · 个人维护 · 中文 README

**面向开发者的 Rust AI agent 运行时：持久可回放会话与多端入口**

用 Rust 实现的 agent 运行时，管理会话/回合/项目生命周期，提供持久记忆、可回放的执行事件历史、内置工具、Skills、MCP 服务端插件、策略与沙箱执行，并支持父子子代理协作。入口包括 TUI 终端命令、HTTP API/SSE 流式服务端与 Web UI、Electron 桌面端，以及 Rust/TypeScript/Swift/Kotlin 的 SDK。安装脚本支持 Linux AMD64/ARM64 与 Apple silicon Mac，自托管可加 --server 或 --connections 参数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化执行事件与可回放 Timeline 历史
- 多 LLM 提供商的模型中立执行
- Skills、MCP 插件、策略与沙箱执行
- Rust/TypeScript/Swift/Kotlin 共享 SDK 架构

## 适用场景

- 在终端通过 TUI 运行 agent 会话
- 自托管 HTTP API 与 Web UI 服务
- 用 SDK 构建接入该运行时的多端应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Open-source AI agent runtime in Rust.** Durable, replayable sessions, multiple LLM providers, memory, Skills, MCP,
> L31: - SDK-first access and shared domain semantics across Web, Desktop, TUI, and gateways

## 星数曲线

```mermaid
xychart-beta
    title "apilots/talos 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-21", "2026-12-22", "2026-12-26", "2027-01-02"]
    y-axis "stars" 19 --> 30
    line [20, 21, 23, 26, 27, 28, 29, 29]
```

2026-12-04 20 → 2027-01-02 29（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `42d725296da2` · [字段定义](../../DATASET.md)*
