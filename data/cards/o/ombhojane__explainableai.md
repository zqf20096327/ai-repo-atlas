# ombhojane/explainableai

⭐ 27 · Jupyter Notebook · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ombhojane/explainableai) · [官网](https://pypi.org/project/explainableai/) · 个人维护

**给机器学习模型做可解释性分析与报告的 Python 库**

以 Python 包形式提供的模型可解释性工具：自动化 EDA、模型性能评估、特征重要性分析、SHAP 集成、交互式可视化，并可对比分析多个模型；通过 Gemini API key 调用 LLM 生成对模型结果和个体预测的自然语言解释，支持一键生成 PDF 报告。面向数据科学使用者，提供 pip 安装与本地源码运行方式，依赖 scikit-learn、SHAP、Matplotlib、XGBoost 等库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SHAP 集成与特征重要性分析
- LLM 生成对模型结果与个体预测的解读（需 GEMINI_API_KEY）
- 一键生成含可视化与解释的 PDF 报告
- 多模型同时训练、评估与对比

## 适用场景

- 训练后快速了解哪些特征驱动模型决策
- 为非技术成员生成模型分析 PDF 报告
- 用自然语言解释单条预测结果
- 同时对比多个机器学习模型的表现

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **ExplainableAI** is a powerful Python package that combines state-of-the-art machine learning techniques with advan
> L24: |🔍 **SHAP Integration**|Deep insights into model behavior using SHAP (SHapley Additive exPlanations).|
> L56: To use LLM-powered explanations, you need to set up the following environment variable:

## 星数曲线

```mermaid
xychart-beta
    title "ombhojane/explainableai 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-07 27 → 2026-12-09 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `977716a88515` · [字段定义](../../DATASET.md)*
