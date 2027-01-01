# ChartMimic/ChartMimic

⭐ 136 · Python · 推送 2026-12-29 · [GitHub](https://github.com/ChartMimic/ChartMimic) · [官网](https://chartmimic.github.io/) · 组织维护 · 中文 README

**面向研究者的 LMM 图表转代码跨模态评测基准**

ICLR 2025 发表的评测基准，通过图表转代码生成任务评估大型多模态模型的视觉理解、代码生成与跨模态推理能力。包含 4,800 条人工整理的（图、指令、代码）三元组，覆盖 18 种常规图表与 4 种高级图表类型、201 个子类，并提供多层级自动评测指标对输出代码与渲染图打分。仓库提供 Python 包、两类评测任务脚本与数据下载方式，已集成进 VLMEvalKit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4,800 条人工整理的（图、指令、代码）三元组，覆盖 22 种图表类型与 201 个子类
- 多层级自动评测指标，评估输出代码与渲染图表
- 支持 Direct Mimic 与 Customized Mimic 两类评测任务
- 被 Qwen3-VL 采纳为多模态编码基准，并集成进 VLMEvalKit

## 适用场景

- 评测多模态模型在图表转代码任务上的表现
- 作为 VLMEvalKit 中的一个基准运行模型评测
- 复现论文中 ICLR 2025 版本的基准结果

## 场景标签

`模型评测` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L21: ChartMimic aims at assessing **the visually-grounded code generation capabilities** of large multimodal models (LMM
> L23: ChartMimic includes **4,800 human-curated (figure, instruction, code) triplets**, which represent the authentic cha

## 星数曲线

```mermaid
xychart-beta
    title "ChartMimic/ChartMimic 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-12", "2027-01-01"]
    y-axis "stars" 134 --> 137
    line [135, 136, 136]
```

2026-11-19 135 → 2027-01-01 136（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `617e51a7bcaf` · [字段定义](../../DATASET.md)*
