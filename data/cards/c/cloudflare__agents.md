# cloudflare/agents

⭐ 6,318 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/cloudflare/agents) · [官网](https://developers.cloudflare.com/agents/) · 组织维护

**开发者在 Cloudflare 上构建和部署 AI Agents 的 SDK**

基于 Cloudflare Durable Objects 的 SDK，提供持久化、有状态、可休眠的 Agent 运行环境，每个 Agent 拥有独立状态、存储与生命周期。内置持久化状态同步、类型安全 RPC、子 Agent 组合、定时任务、WebSocket、AI 聊天、MCP 服务端/客户端、多步工作流、语音管线、浏览器内 Agent、沙箱执行与可观测性等能力。以 npm 包分发，附 30+ 自包含示例，需 Node 24+ 参与开发。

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

- 基于 Durable Objects 的持久化有状态 Agent 运行环境，空闲休眠按需唤醒
- MCP 服务端/客户端与 WebMCP 浏览器桥接
- 语音管线（STT/TTS/VAD）与浏览器内 Agent（agents/browser）
- Code Mode：LLM 生成可执行 TypeScript 调用工具

## 适用场景

- 为每个用户/会话部署独立的有状态 AI 助手
- 构建支持 MCP 的 Agent 服务端或客户端
- 搭建带人工审批的多步 Agent 工作流
- 开发实时语音 Agent 应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: Agents are persistent, stateful execution environments for agentic workloads, powered by Cloudflare Durable Objects.
> L82: |`agents`|Core SDK — Agents, routing, Voice, Channels, scheduling, MCP, workflows, x402, browser agents|

## 星数曲线

```mermaid
xychart-beta
    title "cloudflare/agents 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6011 --> 6338
    line [6038, 6142, 6155, 6161, 6173, 6184, 6197, 6209, 6215, 6230, 6233, 6238, 6245, 6256, 6257, 6260, 6261, 6262, 6270, 6273, 6278, 6282, 6288, 6295, 6298, 6308, 6311]
```

2026-11-25 6,038 → 2026-12-24 6,311（+273）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7ccf0932e7ce` · [字段定义](../../DATASET.md)*
