# tylergibbs1/surge

⭐ 27 · Python · MIT · 推送 2026-10-28 · [GitHub](https://github.com/tylergibbs1/surge) · [官网](https://surgeforecast.com) · 个人维护

**美国电网日前负荷概率预测库与服务，覆盖 53 个平衡机构**

面向美国电网的日前负荷预测工具：提供微调后的 Chronos-2 模型（基于 7 年 EIA-930 负荷数据训练）、Python 数据拉取与整编库、FastAPI 推理服务及托管 playground。模型 checkpoint 从 Hugging Face 自动下载，需配置免费的 EIA API key。README 详细披露评估协议修订、数据缺陷校正与校准偏差（80% 区间实际覆盖约 76%）等限制。v2 checkpoint 未按新协议重新评分，标注为未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微调 Chronos-2 模型，覆盖 53 个上报需量的平衡机构
- FastAPI 推理服务，支持 NDJSON 流式输出与 OpenAPI 文档
- 含因果性校验的评估协议（causal_guard 验证协变量策略）
- Next.js playground 提供地图、网格、实时曲线等四种视图

## 适用场景

- 获取美国各平衡机构的日前负荷概率预测
- 自建电网负荷预测 API 服务
- 研究负荷预测中天气协变量的使用方式

## 场景标签

`微调` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Open, probabilistic day-ahead load forecasts for the US power grid.**
> L18: *Chronos-2 fine-tuned on 7 years of EIA-930 load + ASOS temperature + calendar

## 星数曲线

```mermaid
xychart-beta
    title "tylergibbs1/surge 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-25 27 → 2026-12-24 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `17607e7496f6` · [字段定义](../../DATASET.md)*
