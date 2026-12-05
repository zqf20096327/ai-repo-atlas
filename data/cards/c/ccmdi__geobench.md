# ccmdi/geobench

⭐ 68 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/ccmdi/geobench) · [官网](https://geobench.org) · 个人维护

**评测 LLM 图像地理定位能力的 GeoGuessr 基准**

以 GeoGuessr 为载体的 LLM 基准：让被测模型根据街景图片猜测位置，按 GeoGuessr 曲线（0-5000 分）打分，并跟踪国家是否正确、pass@k/pass^k、均值离散度、token 用量与耗时，可换算成本。提供数据集生成（基于 GeoGuessr 地图 id）、运行报告构建（仅读取本地 traces，不调用模型）和浏览器内对比猜测结果的可视化。面向想测试模型空间推理泛化能力的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 GeoGuessr 0-5000 分曲线打分并统计 country_correct
- 输出 pass@k、pass^k、均值/离散度、token 与成本指标
- 报告构建仅读取已保存 traces，不调用模型
- 提供数据集生成与浏览器猜测对比可视化

## 适用场景

- 评测各 LLM 基于图片做地理定位的空间推理能力
- 构建自定义 GeoGuessr 地图数据集并批量跑分
- 对比多次运行的结果并生成 Markdown 报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: GeoBench is a benchmark for evaluating how well large language models can geolocate images, through the context of G
> L15: Fill in the key for each provider you want to test in `.env`.

## 星数曲线

```mermaid
xychart-beta
    title "ccmdi/geobench 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-27", "2026-12-04", "2026-12-05"]
    y-axis "stars" 64 --> 69
    line [65, 66, 65, 66, 67, 68, 68]
```

2026-11-02 65 → 2026-12-05 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3ef85fffe2da` · [字段定义](../../DATASET.md)*
