# giscience-fsu/sperrorest

⭐ 21 · R · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/giscience-fsu/sperrorest) · [官网](https://giscience-fsu.github.io/sperrorest/) · 组织维护

**R 空间模型验证包：面向部署条件的误差与变量重要性估计**

sperrorest 是一个 R 包，用于在设计条件与部署条件存在差异时估计预测模型的性能：支持非空间交叉验证、空间分区、缓冲重采样以及面向部署预测距离的目标信息设计；提供校准/密度比加权、参考尺度调整后的指标重估、预测与溯源保留、持久化运行恢复与外部会话监控。v4 接口将验证设计、模型执行与性能评估分离，兼容 mlr3/caret/tidymodels，保留 v3 调用接口，需 R ≥ 4.1。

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

- 空间分区、缓冲重采样与目标信息验证设计
- 校准/密度比加权估计部署导向性能，权重不改变拟合模型
- 保留预测与溯源，支持持久化运行恢复与独立复评
- 与 mlr3、caret、tidymodels 互操作

## 适用场景

- 评估空间预测模型在部署区域/条件下的真实误差
- 诊断训练与部署数据几何、环境条件差异
- 对已发表的空间建模结果做事后支持尺度调整
- 构建可复现的空间机器学习验证流程

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Spatial and deployment-oriented model validation in R.**
> L13: - **Design validation experiments.** Use conventional nonspatial CV, spatial blocking, buffered resampling or targe
> L15: - **Estimate deployment-oriented performance.** Use calibration or density-ratio weights, inspect empirical overlap

## 星数曲线

```mermaid
xychart-beta
    title "giscience-fsu/sperrorest 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-21 21 → 2026-12-22 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fa7b438b5f04` · [字段定义](../../DATASET.md)*
