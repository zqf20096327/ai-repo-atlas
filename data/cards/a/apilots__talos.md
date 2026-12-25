# apilots/talos

⭐ 28 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/apilots/talos) · [官网](https://talos.love) · 组织维护 · 中文 README

**Rust 编写的开源 AI agent 运行时，支持会话持久化与多端入口**

用 Rust 实现的 AI agent 运行时：管理会话、回合、项目与时间线生命周期，执行事件持久化且历史可回放，内置记忆、Skills、MCP 插件、策略与沙箱执行，支持父子子代理协作。产品入口包括 TUI 客户端、HTTP API/SSE 服务器与托管 Web UI、Electron 桌面端及多语言 SDK，各端共享同一运行时与 SDK 契约。面向需要构建或运行 agent 的开发者，通过安装脚本部署，支持 Linux AMD64/ARM64 与 Apple silicon Mac。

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

- 持久化、可回放会话的事件时间线
- 模型中立执行，接入多个 LLM 提供商
- 内置工具、Skills、MCP、策略与沙箱执行
- TUI/Web/Desktop/SDK 多端共享 SDK 契约

## 适用场景

- 搭建一个可回放历史的多端 agent 服务
- 在终端里以 TUI 方式运行 agent 会话
- 通过本地+云端 Worker 分发 agent 执行

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Open-source AI agent runtime in Rust.** Durable, replayable sessions, multiple LLM providers, memory, Skills, MCP,
> L25: - Model-neutral agent execution with multiple LLM providers
> L29: - Built-in tools, Skills, MCP server plugins, policy, and sandbox execution

## 星数曲线

```mermaid
xychart-beta
    title "apilots/talos 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 15 --> 29
    line [16, 18, 20, 21, 23, 26, 27, 28, 28]
```

2026-12-02 16 → 2026-12-25 28（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0940d992e2c7` · [字段定义](../../DATASET.md)*
