# framerslab/agentos

⭐ 696 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**TypeScript AI agent 框架：带认知记忆与多智能体编排**

面向构建持久化记忆、多智能体协作与运行时工具生成能力的 TypeScript 框架。提供 sessions 会话历史、认知记忆（8 种机制含 Ebbinghaus 衰减）、7 种编排策略的 agency() 团队、RAG 管线（7 种向量后端）、guardrails、语音与电话管线，以及 37 个频道扩展包。通过统一 API 接入 15 个模型提供方（含 Ollama、Claude CLI 等）。以 npm 包发布，要求 Node.js 22+，Apache-2.0 许可；完整运行时的 guardrails/retrieval/voice 仅在 GMI 路径运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化认知记忆：Ebbinghaus 衰减与 8 种神经科学机制
- 7 种多智能体编排策略（sequential/debate/graph/hierarchical 等）
- 运行时工具锻造：agent 自写 JS 函数并经测试与 LLM 评审后入列
- RAG 管线：7 种向量后端、GraphRAG、HyDE、本地重排序

## 适用场景

- 构建能记住每位用户的导师/助手/陪伴类 agent
- 用 agency() 搭建研究与写作多智能体团队
- 基于自有文档构建带引用与重排序的检索问答
- 接入语音管线与电话线路构建语音 agent

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7: **AgentOS is an open-source TypeScript AI agent framework for building agents that remember, adapt, work in multi-ag
> L22: Give an agent sessions that carry conversation history through long-running exchanges and add optional persistent c
> L96: |**Choose a model provider**|LLM providers: **15** (13 by API key or base URL + 2 local CLI): OpenAI, Anthropic, Ge

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/agentos 星数(近 11 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 687 --> 697
    line [688, 689, 690, 691, 693, 692, 693, 694, 695, 696, 696]
```

2026-11-12 688 → 2026-12-11 696（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c3f47986e919` · [字段定义](../../DATASET.md)*
