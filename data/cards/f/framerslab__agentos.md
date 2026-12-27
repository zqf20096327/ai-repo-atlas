# framerslab/agentos

⭐ 700 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**TypeScript AI agent 框架：持久记忆、多智能体协作与护栏运行时**

以 npm 包形式发布的 TypeScript 运行时，为持久化 agent 提供：混合 BM25+向量记忆与 GraphRAG、SOUL.md 角色文件与 HEXACO 人格、默认开启的假前提检查护栏（createPremiseGuard 可嵌入 Mem0/Mastra/Vercel AI SDK/LangGraph 等现有栈）、7 种策略的多智能体编排与花费上限（SpendBudget/CostGuard）、STT/TTS 与电话、37 个消息渠道适配。要求 Node.js 22+。README 大量列出基准对比数字与月度预算配方，自述为 Apache-2.0。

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

- 混合 BM25 + 向量召回 + RRF + 重排序 + 艾宾浩斯衰减的记忆系统
- 默认开启的 PremiseContradictionGuardrail 假前提检查
- agency() 提供 7 种多智能体团队策略与花费上限
- 37 个消息渠道适配器与 STT/TTS/电话语音支持

## 适用场景

- 构建有长期记忆的客服/账单助手，拦截用户虚假的历史承诺
- 做跨会话持久的陪伴、家教与游戏 NPC
- 组织多智能体写作-审阅等工作流团队并控制预算
- 跨网页、WhatsApp 与电话渠道共享同一助手记忆

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Open-source TypeScript runtime (Apache-2.0) for persistent AI agents: Hybrid memory and character files, pre-commi
> L38: `agency()` coordinates `7` team strategies (`graph`, `sequential`, `parallel`, `debate`, `review-loop`, `hierarchic
> L44: `AgentOS.create()` shares one cognitive memory store, persona definition, and streaming guardrail pipeline across S

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/agentos 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-27"]
    y-axis "stars" 691 --> 701
    line [693, 692, 693, 694, 695, 696, 698, 699, 700]
```

2026-11-28 693 → 2026-12-27 700（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d56e1b1b4d89` · [字段定义](../../DATASET.md)*
