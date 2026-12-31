# FloofLogic/Floofclaw

⭐ 13 · C · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/FloofLogic/Floofclaw) · [官网](https://floofclaw.com/) · 个人维护

**轻量 C11 持久化 AI agent 运行时：事件驱动、可重启、可审计**

以 C11 编写的 agent 运行时，将消息、定时器、API 调用与 worker 结果组织为可检查的事件驱动循环（floop），混合确定性脚本步骤与 LLM 步骤，基于追加式事件日志实现重启恢复与重放。支持 SSE 流式输出、工具调用与渐进式工具发现、外部策略门控，内置 WS/Discord/IRC/Telegram 适配器，可通过 MCP 配置接入工具。源码构建约 577 KiB，支持 macOS、Linux 与 Android ARM64，提供预编译二进制。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事件驱动 floop 循环：确定性脚本与 LLM 步骤可任意组合
- 追加式 event_log.jsonl 作为持久状态，支持重启恢复与重放
- 原生 SSE 流式输出、工具调用与渐进式工具发现
- 通用外部策略门控（allow/deny/defer，fail-closed）

## 适用场景

- 在本地持久运行后台 AI agent 任务，重启后从中断处继续
- 对 agent 的每次执行做事件级审计与重放
- 通过策略门控在执行前拦截或放行 agent 动作
- 在资源受限设备上运行本地 agent 工作流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: **FloofClaw is a tiny C11 runtime for durable AI workflows.** It turns messages,
> L65: > FloofClaw is not another chatbot framework. It is a tiny event-driven engine
> L111: A **floop** is a declarative bundle of ordered, event-gated steps. The C kernel

## 星数曲线

```mermaid
xychart-beta
    title "FloofLogic/Floofclaw 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `163671fdc0dc` · [字段定义](../../DATASET.md)*
