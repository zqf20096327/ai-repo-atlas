# framerslab/agentos

⭐ 694 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**TypeScript AI agent 框架：给开发者构建带认知记忆与多智能体协作的应用**

面向 TypeScript 开发者的开源 AI agent 框架，基于 Node.js 22+/ESM，经 npm 安装。核心机制：会话携带对话历史，可选持久认知记忆（含 Ebbinghaus 衰减等 8 种机制）；agency() 提供 7 种多智能体编排策略；agent 可在运行时自行编写工具（含测试与 LLM 审查流程）；内置 RAG 管线（7 种向量后端）、6 种 guardrails 包、语音与电话管线、37 个渠道扩展包；14 家 LLM 提供商经统一 API 调用。提供 LongMemEval-S/M 基准结果及复现方法。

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

- 持久认知记忆：8 种机制，含 Ebbinghaus 衰减与检索诱导遗忘
- 7 种多智能体编排策略，支持运行时专家 spawn 与人工审批门
- 运行时工具锻造：agent 编写函数，经测试用例与 LLM 审查后加入工具列表
- RAG 管线支持 7 种向量后端、GraphRAG、HyDE 与重排序

## 适用场景

- 构建能记住每个用户的辅导、助手或陪伴类应用
- 组建研究和写作类的多智能体团队
- 基于自有文档生成带引用依据的回答
- 搭建语音 agent 与电话线路接入

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7: **AgentOS is an open-source TypeScript AI agent framework for building agents that remember, adapt, work in multi-ag
> L22: Give an agent sessions that carry conversation history through long-running exchanges and add optional persistent c
> L84: |**Choose a model provider**|LLM providers: **14** (12 by API key or base URL + 2 local CLI): OpenAI, Anthropic, Ge

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/agentos 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-07"]
    y-axis "stars" 680 --> 695
    line [681, 685, 686, 687, 688, 689, 690, 691, 693, 692, 693, 694]
```

2026-11-07 681 → 2026-12-07 694（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1d157f1d05db` · [字段定义](../../DATASET.md)*
