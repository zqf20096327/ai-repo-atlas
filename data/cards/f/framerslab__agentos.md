# framerslab/agentos

⭐ 702 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**给 TypeScript 开发者的持久化 AI Agent 运行时框架**

基于 Node.js 22+（ESM）的开源 TypeScript 运行时（Apache-2.0），面向构建持久化 AI Agent 的开发者。提供混合记忆检索（BM25 + 密集向量 + RRF + 交叉编码器重排）、SOUL.md 角色文件与 HEXACO 人格、默认开启的前置错误前提检查守栏、7 种策略的多 Agent 编排（agency()）与带检查点的 DAG 工作流、运行时工具生成（node:vm/QuickJS WASM）、SpendBudget/CostGuard 花费上限，以及 STT/TTS、电话和 37 个消息通道适配。npm 安装，需配置所接 LLM 的 API key。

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

- createPremiseGuard() 可接入既有 Mem0/Mastra/LangGraph 等记忆栈并保留原数据库
- agency() 支持 7 种团队策略与人工审批门控、SpendBudget 花费上限
- 混合记忆：BM25+向量召回、RRF 融合、交叉编码器重排、Ebbinghaus 衰减、两层 Stacked GraphRAG
- STT/TTS（Deepgram/ElevenLabs/Whisper）、电话（Twilio/Telnyx/Plivo）与 37 个消息通道适配

## 适用场景

- 构建需要跨会话记住用户历史的教学/陪伴类对话 Agent
- 给客服系统加一层防错误前提写入记忆的守栏
- 编排写作-审阅等多 Agent 协作流水线并控制花费
- 打通 WhatsApp、网页与电话的多渠道语音助手

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L2:  AgentOS: Open-Source TypeScript Runtime for Persistent AI Agents
> L7: **Open-source TypeScript runtime (Apache-2.0) for persistent AI agents: Hybrid memory and character files, pre-commi
> L55: npm install @framers/agentos

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/agentos 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 691 --> 703
    line [692, 693, 694, 695, 696, 698, 699, 700, 701, 702, 702]
```

2026-12-03 692 → 2027-01-01 702（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5303bc6e7c3e` · [字段定义](../../DATASET.md)*
