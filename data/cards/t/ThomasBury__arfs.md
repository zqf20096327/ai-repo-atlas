# ThomasBury/arfs

⭐ 146 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ThomasBury/arfs) · 个人维护

**Python 特征选择库：为 ML 建模筛出全部相关特征**

ARFS 是一个 Python 特征选择库，实现 All Relevant Feature Selection 方法族，包括 Leshy（基于 Boruta/BorutaPy）、BoostAGroota（基于 BoostARoota）、GrootCV（用 LightGBM 在交叉折叠中比较 SHAP 贡献与打乱副本）以及 MRMR 和 Lasso 选择器。提供可复现的 sklearn 式 pipeline，将编码器、选择器与模型串接并拟合到训练数据。支持分类变量处理、分箱学习、时间序列评估等，附教程文档。面向做机器学习特征工程的建模者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 Leshy、BoostAGroota、GrootCV、MRMR、Lasso 多种选择器
- GrootCV 基于 LightGBM SHAP 贡献跨折叠比较打乱副本
- 可复现 sklearn pipeline：编码器+选择器+模型可克隆重拟合
- 提供方法选择器与基础/进阶教程

## 适用场景

- 建模前筛出与目标相关的全部特征并剔除噪声列
- 回归/分类任务中用 GrootCV 对比打乱特征做选择
- 数值分箱与类别分组的树预处理
- 时间序列数据的特征选择评估

## 场景标签

 · 领域:机器学习/特征工程

## 证据(README 行号)

> L1: # ARFS feature selection
> L36: GrootCV uses LightGBM to compare each predictor's importance with shuffled
> L80: Leshy builds on Boruta and

## 星数曲线

```mermaid
xychart-beta
    title "ThomasBury/arfs 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-12-03", "2026-12-17"]
    y-axis "stars" 144 --> 147
    line [145, 146, 146]
```

2026-11-18 145 → 2026-12-17 146（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1d82aa6b6d7e` · [字段定义](../../DATASET.md)*
