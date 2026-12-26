# giscience-fsu/sperrorest

⭐ 21 · R · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/giscience-fsu/sperrorest) · [官网](https://giscience-fsu.github.io/sperrorest/) · 组织维护

**R 包：面向部署场景的空间交叉验证与模型评估**

R 语言包，用于预测模型的空间与部署导向验证：支持非空间 CV、空间分块、缓冲重采样与目标加权交叉验证（TWCV），可将验证设计、模型执行与性能评估分离，允许在同一分区上比较模型并对保留预测做重复评估，还支持测量误差与空间支持变化的调整。要求 R 4.1+，开发版可从源码安装，CRAN 提供发布版，可选功能需额外依赖包。面向使用空间数据的统计/机器学习建模者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 目标加权交叉验证（TWCV）将验证对齐到指定部署域
- 验证设计、模型执行与性能评估三段式接口
- 支持 mlr3、caret、tidymodels 等学习器接入空间验证
- 保留预测与溯源，支持持久化运行、断点续跑与结果导出

## 适用场景

- 用空间分块交叉验证评估土壤/环境预测模型的泛化性能
- 诊断训练数据与部署场景之间的差异并做加权校正
- 对已发表的性能摘要做事后支持调整与可复现性归档

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Spatial and deployment-oriented model validation in R.**
> L13: The version 4 interface separates **validation design**, **model execution** and **performance assessment**. You ca

## 星数曲线

```mermaid
xychart-beta
    title "giscience-fsu/sperrorest 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-21 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `39449f09b6e5` · [字段定义](../../DATASET.md)*
