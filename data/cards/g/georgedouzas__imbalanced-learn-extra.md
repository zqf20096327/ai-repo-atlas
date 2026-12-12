# georgedouzas/imbalanced-learn-extra

⭐ 34 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/georgedouzas/imbalanced-learn-extra) · [官网](https://georgedouzas.github.io/imbalanced-learn-extra/) · 个人维护

**为 imbalanced-learn 扩展新颖过采样算法的 Python 库**

imbalanced-learn-extra 是一个扩展 imbalanced-learn 的 Python 包，收录因新颖或引用量较低而未进入 imbalanced-learn 的算法，当前提供聚类型过采样算法的通用接口与 Geometric SMOTE（支持数值与类别特征）。所有类遵循 imbalanced-learn API 与 scikit-learn 数据约定，提供 fit 与 fit_resample 方法。通过 PyPI 安装，SOM 聚类器需可选依赖；开发安装使用 PDM 与 uv。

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

- 聚类型过采样算法的通用接口
- Geometric SMOTE 作为 SMOTE 的替代实现，支持数值与类别特征
- 遵循 imbalanced-learn API，提供 fit/fit_resample 方法
- SOM 聚类器提供可选依赖安装路径

## 适用场景

- 对不平衡数据集做聚类型过采样预处理
- 使用 Geometric SMOTE 处理含类别特征的样本生成
- 在不平衡学习流程中扩展 imbalanced-learn 可用算法

## 场景标签

 · 领域:机器学习/数据预处理

## 证据(README 行号)

> L17: `imbalanced-learn-extra` is a Python package that extends [imbalanced-learn]. It implements algorithms that are not
> L22: - The Geometric SMOTE algorithm. It is a geometrically enhanced drop-in replacement for SMOTE, that handles numeric

## 星数曲线

```mermaid
xychart-beta
    title "georgedouzas/imbalanced-learn-extra 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-10 34 → 2026-12-12 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `fb11efa68bac` · [字段定义](../../DATASET.md)*
