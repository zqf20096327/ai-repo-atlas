# negareri/fmri-connectome-mdd

⭐ 13 · Jupyter Notebook · 推送 2026-11-27 · [GitHub](https://github.com/negareri/fmri-connectome-mdd) · 个人维护

**静息态 fMRI 功能连接与 MDD 分类的 Colab 教学流水线**

四个按序运行的 Jupyter/Colab 笔记本构成端到端流程：从 OpenNeuro ds002748 数据集的 fMRIPrep 衍生数据出发，经 AAL3 图谱提取 166 个 ROI 时间序列（含去趋势、带通滤波与混杂回归），计算 Pearson 与偏相关两种功能连接矩阵（每人 13,695 条边特征），再比较 ANOVA/LASSO/PCA 特征表示与 SVM/KNN/随机森林共 24 种分类配置，以平衡准确率为主指标。README 明确说明这是教学/探索性研究流程，样本仅 72 人且无外部测试集，结果不构成临床性能估计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段笔记本流水线：下载衍生数据→ROI 提取→连接组计算→分类对比
- Pearson 与偏相关两种连接度量，各 13,695 条边特征
- ANOVA/LASSO/PCA 特征表示 × SVM/KNN/随机森林共 24 种配置对比
- 以平衡准确率为主指标应对 51 MDD/21 HC 的类别不平衡

## 适用场景

- 在 Colab 上复现静息态 fMRI 功能连接分析流程
- 学习脑连接组特征提取与机器学习分类的完整实现
- 作为高维小样本神经影像分类的教学示例

## 场景标签

`教程课程` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: The project uses fMRIPrep derivatives of the OpenNeuro **ds002748** dataset to extract AAL3 ROI time series, estima
> L21: - **Four notebooks, one pipeline:** from raw OpenNeuro derivatives to a comparison of 24 classification configurati

## 星数曲线

```mermaid
xychart-beta
    title "negareri/fmri-connectome-mdd 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 14
    line [10, 11, 13, 13]
```

2026-12-21 10 → 2027-01-01 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ff2e1b6391b9` · [字段定义](../../DATASET.md)*
