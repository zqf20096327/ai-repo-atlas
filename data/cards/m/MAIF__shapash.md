# MAIF/shapash

⭐ 3,299 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/MAIF/shapash) · [官网](https://maif.github.io/shapash/) · 组织维护

**机器学习模型可解释性 Python 库，生成解释可视化与审计报告**

Python 库，为监督学习模型（回归、二分类、多分类）提供可解释性与可读性支持：基于 Shap 或 Lime 后端计算贡献值，通过 Webapp 在全局与局部解释之间导航，支持特征分组、子群体分析、解释质量指标（Stability/Consistency/Compacity），并生成独立 HTML 审计报告；SmartPredictor 对象支持 API 或批量模式部署局部解释。兼容 CatBoost、XGBoost、LightGBM、sklearn 集成、线性模型与 SVM，支持 Python 3.11–3.14，另有面向文本分类器的 NLP 解释模块（预览）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 SHAP/Lime 后端计算贡献值，兼容多种模型类型
- Webapp 支持全局与局部解释导航及样本筛选
- 生成独立 HTML 审计报告，布局可用 YAML 配置
- NLP 模块提供 token 级文本分类解释与 What-if Lab

## 适用场景

- 训练后向团队和非数据背景同事展示模型特征贡献
- 生成模型审计文档供内审、风控、合规部门使用
- 部署时通过 API 或批处理输出局部解释摘要
- 分析文本分类器中哪些词驱动了预测

## 场景标签

 · 领域:机器学习/模型可解释性

## 证据(README 行号)

> L17: Shapash is a Python library designed to **make machine learning interpretable and comprehensible for everyone**. It
> L86: **Shapash** is an overlay package for libraries focused on model interpretability. It uses Shap or Lime backend

## 星数曲线

```mermaid
xychart-beta
    title "MAIF/shapash 星数(近 15 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3268 --> 3305
    line [3271, 3272, 3275, 3290, 3294, 3297, 3298, 3300, 3301, 3302, 3300, 3299, 3300, 3299, 3299]
```

2026-11-13 3,271 → 2026-12-12 3,299（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b65a2d5616f2` · [字段定义](../../DATASET.md)*
