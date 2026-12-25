# NITISH-R-G/campaign-intelligence-agent

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/NITISH-R-G/campaign-intelligence-agent) · [官网](https://www.hackerrank.com/contests/hackerrank-orchestrate-december26/challenges/are-the-campaigns-working/leaderboard) · 个人维护

**营销决策多模态 AI Agent：分析活动证据、评估实验并做预算分配**

面向营销决策的多模态 AI Agent：给定活动目标、预算、证据截止时间与安全约束，推荐资助哪些广告变体、冻结哪些支出，并引用支持性来源记录。架构上由 OpenAI Responses API 驱动工具选择，本地工具经 SQLite 查询数据、检查媒体、计算指标与可行性，另有独立评估通道重算证据并给出语义判定。提供无密钥 CLI 检查、回归测试与成本/延迟记录。适配器针对 12 月挑战赛数据模型，OCR 仅用英文训练数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM tool calling 决定检查哪些证据，Python/SQLite 计算并验证结果
- 多模态证据分离文案、CTA、受众语言、图片文字、音频与视频
- 约束优化处理不可拆分预订、互斥、共享上限与市场规则
- 独立评估通道保留输入、证据、检查与用量记录供本地审计

## 适用场景

- 给定预算与安全约束，生成广告变体的资金分配建议
- 重构实验对照组并标记重叠、混淆与未决结果
- 本地复现带审计记录的 Agent 评测流程

## 场景标签

`模型评测` `LLM 可观测性` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L20: An evidence-driven multimodal AI agent for campaign analysis, experiment evaluation and constrained budget allocati
> L30: Given a campaign objective, available budget, evidence cutoff and safety constraints, the agent recommends which ad
> L44: The Responses API proposes investigations and decisions. Local tools query SQLite, inspect media, calculate metrics

## 星数曲线

```mermaid
xychart-beta
    title "NITISH-R-G/campaign-intelligence-agent 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-17 5 → 2026-12-25 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f97314cefd74` · [字段定义](../../DATASET.md)*
