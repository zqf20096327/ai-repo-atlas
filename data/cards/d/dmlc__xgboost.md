# dmlc/xgboost

⭐ 29,240 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/dmlc/xgboost) · [官网](https://xgboost.readthedocs.io/) · 组织维护

**面向数据科学者的分布式梯度提升树库**

XGBoost 是一个分布式梯度提升库，实现 Gradient Boosting 框架下的机器学习算法，提供并行树提升（GBDT/GBM）。同一份代码可运行在单机及 Kubernetes、Hadoop、SGE、Dask、Spark、PySpark 等分布式环境，可处理超过十亿样本规模的问题。以库形式提供，经 PyPI、Conda、CRAN 等渠道分发，支持 Python、R 等多种语言，源自华盛顿大学研究项目，基于 Apache-2 许可证发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.9 天,年发版 9,400 位贡献者
- 涨星:近 1 天 **+1**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 49,718(80 个 release)

## 能力要点

- 并行树提升（GBDT/GBM）实现
- 同一代码运行于 Kubernetes/Hadoop/SGE/Dask/Spark/PySpark 等分布式环境
- 支持 Python、R、Java、Scala、C 等多语言接口
- 支持 Colab 在线运行

## 适用场景

- 在单机或 Spark/Dask 集群上训练梯度提升模型
- 处理十亿级样本的分类回归问题

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L20: XGBoost is an optimized distributed gradient boosting library designed to be highly ***efficient***, ***flexible***
> L23: The same code runs on major distributed environment (Kubernetes, Hadoop, SGE, Dask, Spark, PySpark) and can solve p

## 星数曲线

```mermaid
xychart-beta
    title "dmlc/xgboost 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 28996 --> 29262
    line [29018, 29021, 29026, 29033, 29038, 29049, 29054, 29055, 29056, 29059, 29072, 29070, 29068, 29066, 29070, 29073, 29081, 29088, 29094, 29102, 29104, 29106, 29109, 29140, 29145, 29233, 29240]
```

2026-11-27 29,018 → 2026-12-26 29,240（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-18 · 置信度 high · 依据 README sha `69dfb64ae0a2` · [字段定义](../../DATASET.md)*
