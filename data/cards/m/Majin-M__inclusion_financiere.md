# Majin-M/inclusion_financiere

⭐ 13 · Jupyter Notebook · MIT · 推送 2026-11-14 · [GitHub](https://github.com/Majin-M/inclusion_financiere) · [官网](https://portfolio-data-lovat.vercel.app/projets/inclusion-financiere/) · 个人维护

**预测个人是否拥有银行账户的机器学习应用与数据管道**

基于东非 FinScope 调查数据（肯尼亚、卢旺达、坦桑尼亚、乌干达）的交互式机器学习项目：从原始 CSV 出发，经 EDA、清洗（缺失值、去重、纠正坦桑尼亚城乡标签反转）、自动化质量检查，训练 Random Forest 分类器，通过 Streamlit 表单实时输出个人拥有银行账户的概率。模型一次性训练并以 joblib 缓存，CSV 变更时用 SHA-256 指纹检测并重训。GitHub Actions 在每次 push 时复现整个管道。作为数据工程师的作品集项目，强调数据工程实践。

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

- 端到端数据管道：原始 CSV→清洗→质量检查→建模→Streamlit 预测
- 自动化质量检查脚本，训练与导出前强制重跑
- 模型缓存机制：按 CSV 的 SHA-256 指纹决定是否重训
- GitHub Actions 持续集成，复现 notebook 与指标一致性校验

## 适用场景

- 输入人口社会特征，估计个人拥有银行账户的概率
- 学习结构化数据管道与数据质量控制的工程实践
- 复现东非 FinScope 调查数据的金融包容性分析

## 场景标签

 · 领域:数据科学/金融科技

## 证据(README 行号)

> L6: Ce projet présente une application interactive de machine learning permettant de prédire la probabilité qu'un indivi
> L32: - **Modèle** : Classifieur Random Forest (200 estimateurs) entraîné sur les données nettoyées, **une fois** : `pyth
> L36: - **Interface** : Formulaire interactif avec sliders, selectbox et labels traduits en français.

## 星数曲线

```mermaid
xychart-beta
    title "Majin-M/inclusion_financiere 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `32dd0c7aa92c` · [字段定义](../../DATASET.md)*
