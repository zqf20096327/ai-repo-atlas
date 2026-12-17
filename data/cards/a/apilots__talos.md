# apilots/talos

⭐ 26 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/apilots/talos) · [官网](https://talos.love) · 组织维护 · 中文 README

**Rust 编写的开源 AI agent 运行时：持久化、可回放的会话管理**

用 Rust 实现的 AI agent 平台，核心是持久化会话与 Turn 生命周期管理、模型无关的多 provider 执行、持久记忆、内置工具与 Skills、MCP 插件、策略与沙箱执行，支持父子子代理协作，执行事件可回放恢复。产品形态覆盖 TUI、HTTP API 服务器、Web UI（React）、Electron 桌面端及 TypeScript/Rust SDK。限制方面：任意位置恢复与外部工具 exactly-once 效果不被保证，Codex、Claude Code 等 provider 仍处于规划状态未可选。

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

- 持久化、可回放的 Session/Turn 生命周期与检查点恢复
- 多 LLM provider 的模型无关 agent 执行
- 内置工具、Skills、MCP 插件、策略与沙箱执行
- TUI / Web / Desktop / SDK 多端入口共享同一运行时

## 适用场景

- 在终端用 TUI 运行可持久恢复的 AI agent 会话
- 自托管 Web UI 与 HTTP API 构建上层 agent 应用
- 基于 SDK 将 agent 能力嵌入自己的客户端

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: Talos is an AI agent platform with durable sessions, provider-based execution,
> L59: Multiple LLM providers are supported by the current Kernel Agent. Codex, Claude
> L84: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "apilots/talos 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-17"]
    y-axis "stars" 15 --> 27
    line [16, 18, 20, 21, 23, 26, 26]
```

2026-12-02 16 → 2026-12-17 26（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `f4caedab746f` · [字段定义](../../DATASET.md)*
