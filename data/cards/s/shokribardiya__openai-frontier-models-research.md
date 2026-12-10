# shokribardiya/openai-frontier-models-research

⭐ 5 · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/shokribardiya/openai-frontier-models-research) · [官网](https://shokribardiya.github.io/Oblivions0.github.io/) · 个人维护

**面向研究者梳理 OpenAI 前沿模型证据与安全风险的报告集**

由 Oblivion Research 编写的研究综合报告仓库，主文档为 RESEARCH_FINDINGS.md，比较 OpenAI 保密内部模型、闭源公开模型与开放权重模型三类系统，围绕 HPIM 与 2026 年 Hugging Face 事件整理公开证据。报告采用证据标签体系（官方披露/独立发现/分析师估计/不可比较），以 GPT-5.6 Sol=100 作归一化参考给出估计区间，附五张图表与 CSV 证据表。属纯文本与数据资料，无可执行代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以证据标签体系区分官方披露、独立发现与分析师估计
- 围绕 HPIM 与 Hugging Face 事件整理公开证据与估计区间
- assets/ 目录含五张图表，data/ 目录含 CSV 证据表
- 覆盖 GPQA Diamond、FrontierCyber 等多个评测的公开数值

## 适用场景

- 查阅 OpenAI 前沿模型的公开评测数据汇总
- 了解 Hugging Face 事件的公开证据与归因估计
- 作为 AI 安全风险评估的参考资料

## 场景标签

 · 领域:AI 安全/研究资料

## 证据(README 行号)

> L2: Independent research on OpenAI frontier models, AI capabilities, evaluations, and emerging safety risks.
> L6: The main research document is `RESEARCH_FINDINGS.md`.
> L8: The `assets/` directory contains the five charts embedded by relative path in the document. The `data/` directory co

## 星数曲线

```mermaid
xychart-beta
    title "shokribardiya/openai-frontier-models-research 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-05 5 → 2026-12-10 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `26e99209eba1` · [字段定义](../../DATASET.md)*
