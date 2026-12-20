# georgedouzas/imbalanced-learn-extra

⭐ 34 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/georgedouzas/imbalanced-learn-extra) · [官网](https://georgedouzas.github.io/imbalanced-learn-extra/) · 个人维护

**扩展 imbalanced-learn 的过采样算法 Python 包**

Python 包，扩展 imbalanced-learn，收录因新颖或引用量低而未进入上游的过采样算法：聚类式过采样通用接口、Geometric SMOTE、Simplicial SMOTE 及其变体、生成式过采样（条件 GAN、ForestFlow、对抗随机森林）、基于 LLM 的表格与文本过采样、嵌入空间过采样、回归过采样等。所有类遵循 imbalanced-learn API，实现 fit 与 fit_resample 方法。用户安装走 PyPI，开发安装需 clone 仓库并用 PDM；SOM 聚类器需可选依赖。提供软件论文引用信息与相关文献列表。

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

- 聚类式过采样通用接口及 Geometric SMOTE、Simplicial SMOTE 等算法
- 生成式过采样：条件 GAN、ForestFlow、对抗随机森林
- LLM 表格/文本过采样与 TextualGradientOptimizer 提示优化
- 遵循 imbalanced-learn API，提供 fit 与 fit_resample 方法

## 适用场景

- 为不平衡分类数据集生成少数类合成样本
- 用 LLM 生成通过 schema 校验的平衡表格数据行
- 对文本类不平衡数据在嵌入空间做过采样
- 将过采样器转换为面向连续目标的回归过采样

## 场景标签

 · 领域:机器学习/数据科学

## 证据(README 行号)

> L17: `imbalanced-learn-extra` is a Python package that extends [imbalanced-learn]. It implements algorithms that are not
> L22: - The Geometric SMOTE algorithm. It is a geometrically enhanced drop-in replacement for SMOTE, that handles numeric
> L34: - LLM tabular oversampling with `LLMTabularOverSampler`, which prompts a caller-supplied LLM with class-balanced ro

## 星数曲线

```mermaid
xychart-beta
    title "georgedouzas/imbalanced-learn-extra 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-20"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-10 34 → 2026-12-20 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `313eb7f6fd66` · [字段定义](../../DATASET.md)*
