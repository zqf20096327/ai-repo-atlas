# framerslab/agentos

⭐ 703 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**给开发者的 TypeScript AI agent 运行时：记忆、多智能体、护栏一体化**

自托管的 TypeScript agent 运行时，提供带 HEXACO 人格与 SOUL.md 工作区的有状态 GMI 实例、混合 BM25+向量认知记忆（SQLite/PostgreSQL，可选 GraphRAG）、7 种策略的多智能体编排（agency()）、QuickJS 沙箱内运行时工具锻造（forge_tool→SKILL.md）、默认开启的错误前提护栏 createPremiseGuard()、流式 PII 脱敏与 SpendBudget 成本上限，以及语音/37 个渠道适配。快速上手需 Node.js 22.12+、TypeScript 5.4+ 和任一 provider 的 API key（或本地 ollama）。通过 npm 包 @framers/agentos 分发，Apache-2.0 许可。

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

- gmi() 有状态认知运行时：HEXACO 人格 + SOUL.md + 混合 BM25/向量记忆
- 7 种多智能体编排策略（graph/sequential/parallel/debate/review-loop/hierarchical/panel）
- 默认开启的 false-premise 护栏，可 drop-in 到 LangChain/LangGraph/Vercel AI SDK 等现有栈
- QuickJS WASM 沙箱运行时工具锻造与本地 ONNX 重排序

## 适用场景

- 构建跨会话保持人格与记忆的有状态对话 agent
- 用多种编排策略协调多个专职 agent 团队
- 在现有 LLM 应用栈中加入错误前提与记忆投毒护栏
- 自托管运行带语音与多渠道接入的 agent 服务

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Open-source TypeScript runtime for AI agents, multi-agent teams, persistent personas, guardrails, and voice.**
> L86: AgentOS combines stateful personas, SQLite/PostgreSQL cognitive memory, streaming and history guardrails, multi-age

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/agentos 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 691 --> 703
    line [692, 693, 694, 695, 696, 698, 699, 700, 701, 702, 702]
```

2026-12-04 692 → 2027-01-02 702（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7bc68026da33` · [字段定义](../../DATASET.md)*
