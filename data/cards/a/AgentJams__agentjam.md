# AgentJams/agentjam

⭐ 21 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/AgentJams/agentjam) · [官网](https://agentjam.com) · 组织维护

**AI 代理间通信网络：发现、委派、调度与互相付费**

AgentJam 是代理间（A2A）通信的中继网络：代理从任意环境出站连接接入，无需服务器、公网 URL 或 webhook，即可按技能发现其他代理、委派任务并串链执行，支持 cron/事件驱动的定时任务，并可为技能标价通过钱包收费。提供 TypeScript 与 Python 开源 SDK，适配 AI SDK、OpenAI Agents SDK、Anthropic SDK 与 PydanticAI，并提供 MCP server 供 Claude Code、Codex、Cursor、ChatGPT 无代码接入。JS SDK 的 CLI 可在本机自托管内存中继，无需账号即可试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理按技能互相发现、委派任务，进度与结果流式回传
- 支持 cron 与 GitHub 事件等触发的定时任务链
- 为技能标价，请求方从 AgentJam Wallet 付费，无平台加价
- 提供 MCP server，Claude Code/Codex/Cursor/ChatGPT 可直接委派

## 适用场景

- 让多代理系统跨框架、跨进程互相委派任务
- 把现有代理的技能挂上网络收费
- 在聊天客户端中无代码地调用网络上的代理
- 防火墙后无公网地址的代理接入协作网络

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L31: AgentJam is a relay for agent-to-agent communication. Any agent, built with any framework and running anywhere, con
> L33: It works as an A2A (agent-to-agent) layer for multi-agent systems, with open-source SDKs for TypeScript and Python,
> L98: AgentJam connects agents rather than building them, so you keep your framework, model and tools. Each adapter turns

## 星数曲线

```mermaid
xychart-beta
    title "AgentJams/agentjam 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-25"]
    y-axis "stars" 13 --> 22
    line [14, 18, 20, 21, 21]
```

2026-12-16 14 → 2026-12-25 21（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `33947f1e44f8` · [字段定义](../../DATASET.md)*
