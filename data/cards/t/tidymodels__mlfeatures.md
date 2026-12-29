# tidymodels/mlfeatures

⭐ 15 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/tidymodels/mlfeatures) · [官网](https://tidymodels.github.io/mlfeatures/) · 组织维护

**声明式特征工程 pipeline 库：一次拟合，处处一致转换**

Python 特征工程框架，将预处理流程声明为按序步骤（recipe），在训练数据上估计统计量后可一致地应用到训练/测试/新数据，避免测试数据统计泄露。支持按名称、角色或类型选择列，记录每步列来源的 lineage，拟合结果可序列化为 JSON/YAML 供部署。通过 narwhals 同时支持 pandas 与 polars，可嵌入 scikit-learn pipeline。需 Python 3.10+，部分步骤需安装可选 extra（scipy、holidays、pyarrow、yaml）。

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

- Train/serve parity：统计量仅在训练数据上估计并复用
- 按名称/角色/类型选择列，替代硬编码列清单
- 拟合后 recipe 可序列化为 JSON 或 YAML 部署
- 经 narwhals 支持 pandas 与 polars，兼容 scikit-learn pipeline

## 适用场景

- 为机器学习模型构建可复现的预处理流程
- 部署时加载序列化的 recipe 对新数据做一致转换
- 数据 schema 变动后仍能正常工作的列选择
- 将 R recipes 风格的工作流迁移到 Python

## 场景标签

 · 领域:机器学习/数据预处理

## 证据(README 行号)

> L10: A framework for declaring, estimating, and applying feature-engineering
> L21: - Train/serve parity: statistics are estimated once on training data and
> L31:  narwhals, scikit-learn

## 星数曲线

```mermaid
xychart-beta
    title "tidymodels/mlfeatures 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-27", "2026-12-29"]
    y-axis "stars" 10 --> 16
    line [11, 12, 13, 14, 15, 15]
```

2026-12-10 11 → 2026-12-29 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f680c32e050b` · [字段定义](../../DATASET.md)*
