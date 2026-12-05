# citizenhicks/mobius

⭐ 620 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/citizenhicks/mobius) · [官网](https://mobius.thinkingsand.dev) · 个人维护

**Rust 编写的编码 agent 运行时：框架+网关+终端/桌面客户端**

面向编码 agent 的开源运行时，包含四部分：Rust agent 框架（session 与模型/工具循环，可插拔模型、沙箱、存储、能力）、自托管 gateway（托管 Bot、聊天、定时任务）、终端客户端与原生 macOS 应用。多设备通过配对码连接同一 gateway，会话在客户端关闭后仍持续。命令在 Seatbelt/Bubblewrap 沙箱中执行，由 Bot 审批策略控制确认；MCP 与 app connector 尚不支持。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 框架支持通过 ModelRouter/Middleware/SandboxBackend 组合自定义 agent
- 自托管 gateway 支持多客户端配对、Bot 配置与定时 Routine
- 命令在 macOS Seatbelt / Linux Bubblewrap 沙箱中执行并 fail closed
- 内置多家 provider 并兼容 OpenAI Responses API 端点

## 适用场景

- 在终端或 macOS 上运行编码 agent 并跨设备续接会话
- 用 Rust 嵌入 agent 框架构建自己的前端
- 自托管 gateway 为多个客户端托管 agent 与定时任务

## 场景标签

`Agent 框架` `编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  An open-source runtime for coding agents.
> L23: |`mobius`|`crates/mobius/`|The agent framework: one session and its model and tool loop, with pluggable models, san
> L24: |`mobius-gateway`|`crates/mobius-gateway/`|The headless server that runs the agents: pairing, Bots, chats, and sche

## 星数曲线

```mermaid
xychart-beta
    title "citizenhicks/mobius 星数(近 22 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 458 --> 657
    line [474, 508, 523, 534, 546, 563, 594, 614, 624, 580, 607, 641, 640, 638, 632, 631, 629, 628, 626, 624, 622, 620]
```

2026-11-10 474 → 2026-12-05 620（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3a5e0f920509` · [字段定义](../../DATASET.md)*
