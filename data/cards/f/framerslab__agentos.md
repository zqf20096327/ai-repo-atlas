# framerslab/agentos

⭐ 702 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**TypeScript 开源 AI agent 运行时：记忆、多智能体与防护**

Apache-2.0 许可的 TypeScript 运行时，面向构建持久化 AI agent 的开发者。提供 gmi() 与 souledAgent() 两种持久记忆会话（混合 BM25+向量召回、SOUL.md 角色文件、HEXACO 性格），agency() 支持 7 种多智能体协作策略并带 SpendBudget/CostGuard 花费上限，workflow() 运行带检查点的 DAG，默认开启 PremiseContradictionGuardrail 前置校验；createPremiseGuard() 可嵌入 Mem0、Mastra、LangGraph 等既有栈。需 Node.js 22+，通过 npm 安装，跨 17 个 LLM 提供商以统一 API 调用。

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

- 默认开启的 false-premise 防护栏，可在发送/写回前校验与历史矛盾的说法
- createPremiseGuard() 可嵌入 Mem0/Mastra/Vercel AI SDK/LangGraph/ElizaOS/pgvector 应用
- agency() 提供 7 种团队策略、人工审批门与花费上限
- 共享记忆与角色定义覆盖 STT/TTS、电话与 37 个消息渠道适配器

## 适用场景

- 构建客服/账单 copilot，拦截基于虚假前提的操作
- 做跨会话记忆持久的陪伴、家教或游戏 NPC
- 编排带预算上限的多 agent 研究与工作流团队
- 跨 WhatsApp、网页与电话渠道共享同一助手状态

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Open-source TypeScript runtime (Apache-2.0) for persistent AI agents: Hybrid memory and character files, pre-commi
> L36: `agency()` coordinates `7` team strategies (`graph`, `sequential`, `parallel`, `debate`, `review-loop`, `hierarchic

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b0dd20fbbd9c` · [字段定义](../../DATASET.md)*
