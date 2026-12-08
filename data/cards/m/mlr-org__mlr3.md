# mlr-org/mlr3

⭐ 1,080 · R · LGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/mlr-org/mlr3) · [官网](https://mlr3.mlr-org.com) · 组织维护

**R 语言机器学习框架：提供训练、预测、重采样等基础构件**

mlr3 是 mlr 在 R 中的重写版本，面向数据科学与机器学习用户，以面向对象（R6）方式提供任务定义、学习器、重采样与性能度量等机器学习基础构件。支持分类、回归等任务的训练与预测、交叉验证重采样与基准测试，并通过 future 抽象实现并行化。本包只实现核心构件，可视化与扩展功能分布在 mlr3learners、mlr3tuning、mlr3pipelines 等扩展包中；运行时依赖刻意保持精简，安装来自 CRAN。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供任务、学习器、重采样、度量等机器学习基础构件
- 基于 future 抽象对重采样与基准测试并行化
- 对象可查询属性与能力（Reflections 机制）
- 由 mlr3learners/mlr3extralearners 等扩展包生态补充学习器

## 适用场景

- 在 R 中完成分类与回归模型的训练和预测
- 对模型做交叉验证重采样与基准比较
- 借助 targets 构建可复现的机器学习工作流

## 场景标签

 · 领域:机器学习/数据科学

## 证据(README 行号)

> L6: Efficient, object-oriented programming on the building blocks of machine
> L111: learner = lrn("classif.rpart", cp = .01)
> L278:  title = {{mlr3}: A modern object-oriented machine learning framework in {R}},

## 星数曲线

```mermaid
xychart-beta
    title "mlr-org/mlr3 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-11-20", "2026-11-23", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1079 --> 1085
    line [1083, 1084, 1083, 1082, 1081, 1082, 1081, 1080, 1080]
```

2026-11-08 1,083 → 2026-12-08 1,080（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8a07e5af29bc` · [字段定义](../../DATASET.md)*
