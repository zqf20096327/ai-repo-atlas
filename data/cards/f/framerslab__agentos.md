# framerslab/agentos

⭐ 699 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**TypeScript 开源 AI agent 运行时：持久记忆+多agent编排+护栏**

以 npm 包发布的 TypeScript AI agent 运行时，核心包括：混合记忆（BM25+稠密向量召回、RRF、重排序、GraphRAG）、SOUL.md/HEXACO 人格文件、多 agent 团队协作（agency() 提供 7 种策略）与 workflow() DAG、预提交虚假前提检查护栏、运行时工具生成（node:vm/QuickJS 沙箱执行）、STT/TTS 与电话及 37 个消息渠道适配。要求 Node.js 22+，通过环境变量配置各提供商 API key，提供按月预算档位的成本上限配置（SpendBudget/CostGuard）。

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

- 混合记忆：BM25+稠密向量召回、RRF、重排序、GraphRAG 与遗忘衰减
- createPremiseGuard() 可嵌入 Mem0/Mastra/LangGraph/pgvector 等既有栈
- agency() 支持 7 种多 agent 协作策略与 SpendBudget/CostGuard 花费上限
- forge_tool 在 node:vm/QuickJS 沙箱中生成并验证运行时工具

## 适用场景

- 构建带持久记忆的客服、陪伴、家教类 agent
- 为已有向量/记忆栈添加虚假前提检查护栏
- 搭建多 agent 研究或工作流团队并控制花费
- 打通 WhatsApp、网页与电话等多渠道语音助手

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Open-source TypeScript runtime (Apache-2.0) for persistent AI agents: Hybrid memory and character files, pre-commi
> L36: `agency()` coordinates `7` team strategies (`graph`, `sequential`, `parallel`, `debate`, `review-loop`, `hierarchic
> L141: |**Multi-Agent Teams & Workflows**|`agency()` (`7` team strategies, provider quorums, approval gates, runtime spec

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/agentos 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 691 --> 700
    line [693, 692, 693, 694, 695, 696, 698, 699, 699]
```

2026-11-27 693 → 2026-12-26 699（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2aa450e6f025` · [字段定义](../../DATASET.md)*
