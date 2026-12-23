# cloudflare/agents

⭐ 6,308 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/cloudflare/agents) · [官网](https://developers.cloudflare.com/agents/) · 组织维护

**在 Cloudflare 上构建部署有状态 AI Agent 的 SDK**

基于 Cloudflare Durable Objects 的 Agent 开发框架：每个 Agent 是持久化、有状态的执行环境，具备独立存储与生命周期，空闲休眠、按需唤醒。提供持久状态同步、类型安全 RPC、子 Agent 组合、调度任务、WebSocket 实时通信、AI 聊天消息持久化与可续流、MCP 服务端/客户端、多步工作流（含人工审批）、语音管线（STT/TTS/VAD）、浏览器内 Agent、沙箱执行、x402 支付与内置可观测性。含核心 SDK 与多个配套包、30+ 示例 demo，需 Node 24+ 参与开发。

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

- 基于 Durable Objects 的持久化有状态 Agent，支持数百万实例按需休眠唤醒
- 内置 MCP 服务端/客户端、WebMCP、AI 聊天（消息持久化、可续流）、工作流与人工审批
- 语音管线：连续 STT、流式 TTS、VAD、中断处理与 SFU 工具
- Code Mode：LLM 生成可执行 TypeScript 调用工具，附隔离沙箱执行

## 适用场景

- 在 Cloudflare 上部署按用户/会话隔离的有状态聊天助手
- 构建需要实时同步、调度任务与人工审批工作流的 Agent 应用
- 搭建 MCP 服务端或浏览器内 Agent
- 开发电话/语音场景的实时语音 Agent

## 场景标签

`语音 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: Agents are persistent, stateful execution environments for agentic workloads, powered by Cloudflare Durable Objects.
> L64: |**MCP**|Act as MCP servers or connect as MCP clients (HTTP, SSE, RPC, elicitation)|

## 星数曲线

```mermaid
xychart-beta
    title "cloudflare/agents 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6003 --> 6335
    line [6030, 6038, 6142, 6155, 6161, 6173, 6184, 6197, 6209, 6215, 6230, 6233, 6238, 6245, 6256, 6257, 6260, 6261, 6262, 6270, 6273, 6278, 6282, 6288, 6295, 6298, 6308]
```

2026-11-24 6,030 → 2026-12-23 6,308（+278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d5e226b6a3e9` · [字段定义](../../DATASET.md)*
