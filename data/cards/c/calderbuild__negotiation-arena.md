# calderbuild/negotiation-arena

⭐ 10 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/calderbuild/negotiation-arena) · [官网](https://negotiation-table.vercel.app) · 个人维护 · 中文 README

**两个 LLM Agent 代用户进行三轮自动谈判并生成共识报告**

A2A 谈判应用：用户经 SecondMe OAuth 登录后，其 AI 分身作为甲方（SecondMe Chat API 驱动），与 DeepSeek 驱动的乙方进行三轮渐进式谈判（阐述立场、让步交换、最终方案），通过 SSE 流式输出对话过程，最终生成含收敛度评分、协议条款、双方让步与未解决分歧的结构化共识报告。谈判策略基于 NeurIPS 2024 LLM-Deliberation 论文；需 Node.js 22 与 SecondMe 开发者账号及 LLM API Key，支持 Vercel 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SecondMe 分身作为甲方、DeepSeek LLM 作为乙方的双 Agent 谈判
- 三轮渐进式让步谈判框架与结构化共识报告（收敛度评分/协议条款/让步/分歧）
- SSE 流式对话与思考状态可视化
- 立场文本标记包裹以防 prompt 注入

## 适用场景

- 模拟年终奖分配、项目排期等场景的双方谈判
- 用自己的 AI 分身替我与对手方自动协商并产出共识报告
- 研究 LLM 多轮谈判与让步策略行为

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: 博弈圆桌是一个 A2A (Agent-to-Agent) 谈判应用。用户通过 SecondMe OAuth 登录后，自己的 AI 分身作为甲方，与 LLM 驱动的乙方进行三轮自动谈判，最终生成结构化的共识分析报告。
> L17: - **甲方 (Agent A):** SecondMe Chat API 驱动，代表用户立场
> L18: - **乙方 (Agent B):** DeepSeek LLM 驱动，扮演谈判对手

## 星数曲线

```mermaid
xychart-beta
    title "calderbuild/negotiation-arena 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ecd02d2d7de3` · [字段定义](../../DATASET.md)*
