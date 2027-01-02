# KirillTushin/target_encoding

⭐ 15 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/KirillTushin/target_encoding) · [官网](https://kirilltushin.github.io/target_encoding/) · 个人维护

**scikit-learn 兼容的目标编码库：交叉拟合防标签泄漏**

提供 TargetEncoder、TargetEncodingClassifier、TargetEncodingRegressor 三个 scikit-learn 兼容类，将类别、数值分箱和特征交互转为目标均值编码。核心机制是交叉拟合：fit_transform 时每行训练数据的统计量来自其他折，避免自身标签参与计算；带 alpha 平滑处理小样本组和未见组。支持二分类、多分类、回归与右删失生存数据，自动交互对搜索，pandas/Polars DataFrame 输入，PyPI 安装，Python 3.9+，MIT 许可。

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

- 交叉拟合编码：训练行统计量来自其他折，防止标签泄漏
- 类别、数值分箱与特征交互在同一管线中编码
- 自动交互对搜索（auto 模式按折内排序选对）
- 提供 SurvivalRanker 处理右删失结局

## 适用场景

- 为表格数据的下游模型生成类别目标编码特征
- 在 scikit-learn 管线中替换 one-hot 编码
- 类别组合（如城市×星期）单独有效的特征构造
- 订单/分组数据防泄漏的分组交叉拟合编码

## 场景标签

 · 领域:机器学习/特征工程

## 证据(README 行号)

> L10: **Turn categories, numeric bins and pairs of features into target means in a scikit-learn pipeline.** A city become
> L117: |Create features for another model|`TargetEncoder`|One column per feature, or per feature and class|
> L121: ### A scikit-learn pipeline

## 星数曲线

```mermaid
xychart-beta
    title "KirillTushin/target_encoding 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-31 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c3b2270a5dfb` · [字段定义](../../DATASET.md)*
