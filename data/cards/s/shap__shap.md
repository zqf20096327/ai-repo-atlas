# shap/shap

⭐ 25,968 · Jupyter Notebook · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shap/shap) · [官网](https://shap.readthedocs.io) · 组织维护

**为 ML 研究者解释任意模型输出的 Shapley 值库**

基于博弈论 Shapley 值的模型解释 Python 库：将特征贡献归因到单个预测，提供多种解释器——树集成的快速精确 TreeExplainer（XGBoost/LightGBM/CatBoost/scikit-learn/pyspark）、深度模型的 DeepExplainer 与 GradientExplainer（TensorFlow/Keras/PyTorch）、线性模型 LinearExplainer、模型无关的 KernelExplainer，以及 transformers NLP 管道支持；配套 force/beeswarm/bar/scatter 等可视化与交互值计算。面向数据分析与建模人员，通过 PyPI/conda 安装，GPU 加速由独立 shap-cuda 包提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.0 天,年发版 6,276 位贡献者
- 涨星:近 1 天 **+2**(自 20261016 起算)
- 安装:pypi 包 `shap` 月下载 8,756,041

## 能力要点

- 树模型高速精确 Tree SHAP（C++ 实现）
- 模型无关的 Kernel SHAP 可解释任意函数
- 深度学习近似算法 DeepExplainer/GradientExplainer
- Hugging Face transformers NLP 管道专用支持

## 适用场景

- 解释 XGBoost/ LightGBM 预测中各特征的贡献
- 可视化 CNN 图像模型的逐像素归因
- 分析 NLP 模型对文本输出的解释
- 计算成对特征交互值挖掘隐藏关系

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: **SHAP (SHapley Additive exPlanations)** is a game theoretic approach to explain the output of any machine learning
> L43: While SHAP can explain the output of any machine learning model, we have developed a high-speed exact algorithm for

## 星数曲线

```mermaid
xychart-beta
    title "shap/shap 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25897 --> 25974
    line [25903, 25905, 25910, 25911, 25912, 25913, 25917, 25920, 25923, 25924, 25925, 25928, 25931, 25935, 25937, 25938, 25942, 25941, 25945, 25946, 25950, 25951, 25954, 25967, 25968]
```

2026-12-02 25,903 → 2027-01-01 25,968（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e609406ee818` · [字段定义](../../DATASET.md)*
