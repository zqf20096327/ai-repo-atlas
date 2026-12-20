# google/doubleml-pipeline

⭐ 140 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/google/doubleml-pipeline) · [官网](https://pypi.org/project/doubleml-pipeline/) · 组织维护

**营销因果推断 Python 库：估计促销/定价/媒体的增量效果与 ROI**

基于 Double Machine Learning 的自动化因果推断流水线，从面板数据（日期×地区×产品）估计促销、折扣、定价与媒体投放的增量 KPI、CATE 与 ROI。FLAML 自动执行干扰模型选择，内置交叉拟合、多次重复估计、聚类稳健置信区间、遗漏变量敏感性分析与 HTML 报告输出。可选的 Saturation DML 阶段建模边际递减并附带预算优化器。由 Google APAP 营销效能团队构建，建立在 doubleml.org 的 DoubleML 包之上；AI 洞察解读部分独立于库本身，不引入 LLM 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- run_full_pipeline 一键完成模型选择、交叉拟合、重复估计、置信区间与诊断报告
- FLAML AutoML 自动调参，候选学习器并行拟合并排名
- 可选 Saturation DML：估计响应曲线并做 KKT 预算分配优化
- 输出自包含 HTML 报告、各阶段 CSV 与 metadata.json

## 适用场景

- 估计上季度折扣带来的额外收入及其 ROI
- 评估电视投放是否已饱和、是否仍值得继续
- 找出促销在哪些地区、哪些月份效果最好并重新分配预算
- 对无法做 A/B 测试的观测数据做敏感性分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: `doubleml-pipeline` estimates the incremental sales and ROI of promotions,
> L13: influence of confounders such as seasonality and holidays, and AutoML (FLAML)
> L67: never saw it) — and `doubleml-pipeline` adds the automation around it: model

## 星数曲线

```mermaid
xychart-beta
    title "google/doubleml-pipeline 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-20"]
    y-axis "stars" 106 --> 143
    line [109, 110, 123, 125, 127, 128, 131, 132, 138, 140, 140]
```

2026-11-21 109 → 2026-12-20 140（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `125c2c1a7ca3` · [字段定义](../../DATASET.md)*
