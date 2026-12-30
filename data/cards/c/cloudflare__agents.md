# cloudflare/agents

⭐ 6,348 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/cloudflare/agents) · [官网](https://developers.cloudflare.com/agents/) · 组织维护

**在 Cloudflare 上构建和部署有状态 AI Agent 的 SDK**

基于 Cloudflare Durable Objects 的 Agent 框架：每个 Agent 是持久的、有状态的执行环境，拥有独立的状态、存储与生命周期，空闲时休眠、按需唤醒。提供 TypeScript SDK，内置可调用方法 RPC、子 Agent 组合、定时任务、WebSocket 实时通信、AI 聊天消息持久化与可恢复流、MCP 服务端/客户端、多步工作流、邮件、语音（STT/TTS/VAD）、浏览器端 Agent、沙箱代码执行、x402 按次付费 API 与可观测性。含 30+ 示例与多个配套包（think、codemode、voice、hono-agents 等）。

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

- 基于 Durable Objects 的持久有状态 Agent，支持每用户/每会话粒度运行
- 内置 MCP 服务端与客户端、多步工作流与人工审批
- Code Mode：LLM 生成可执行 TypeScript 调用工具，沙箱隔离执行
- 语音管线：持续 STT、流式 TTS、VAD 与打断处理

## 适用场景

- 在 Cloudflare 上部署按用户/会话隔离的有状态聊天助手
- 构建同时作为 MCP 服务端或客户端的 Agent 应用
- 开发带人工审批的多步自动化工作流
- 搭建电话/浏览器语音 Agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: Agents are persistent, stateful execution environments for agentic workloads, powered by Cloudflare Durable Objects.
> L81: |`agents`|Core SDK — Agents, routing, Voice, Channels, scheduling, MCP, workflows, x402, browser agents|

## 星数曲线

```mermaid
xychart-beta
    title "cloudflare/agents 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 6168 --> 6364
    line [6184, 6197, 6209, 6215, 6230, 6233, 6238, 6245, 6256, 6257, 6260, 6261, 6262, 6270, 6273, 6278, 6282, 6288, 6295, 6298, 6308, 6311, 6318, 6327, 6333, 6337, 6348]
```

2026-12-01 6,184 → 2026-12-30 6,348（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f4a4ab316d57` · [字段定义](../../DATASET.md)*
