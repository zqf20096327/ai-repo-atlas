# Vela-Research/think-reason-learn

⭐ 26 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Vela-Research/think-reason-learn) · [官网](https://thinkreasonlearn.com/) · 组织维护

**面向预测任务的决策库：用 LLM 推理给出可解释预测**

由 Vela Research 与牛津大学开发的 Python 库，将决策树、规则森林、短策略等经典 ML 结构与语言模型推理结合，每个预测附带其背后的问题或规则。模型遵循 scikit-learn 接口（fit/predict/cross_val_score），Think/Reason/Learn 三段式分工由配置的模型完成。提供磁盘缓存、成本估算与 max_cost_usd 上限控制、并发与重试管理、异步接口。要求 Python 3.13+，画树需 Graphviz。首批应用在风险投资领域，也附钓鱼邮件识别示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 GPTree、Random Rule Forest、Policy Induction 等 5 种推理型模型
- 完整兼容 scikit-learn 接口：clone/GridSearchCV/Pipeline/pickling/save/load
- 磁盘答案缓存与成本估算、max_cost_usd 预算上限、速率限制与重试机制
- 支持多 provider 配置、回退顺序元组与 OpenAI 兼容服务器

## 适用场景

- 在风险投资场景构建可解释的预测模型
- 用自然语言问题替代数值分裂训练决策树式分类器
- 需要控制 LLM 调用成本并断点续跑的批量预测任务

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L4: TRL is an open-source Python library that extends classical machine learning with language-based reasoning. It
> L7: every model is a scikit-learn classifier.
> L25: - **GPTree**: a decision tree whose splits are questions written by a language model.

## 星数曲线

```mermaid
xychart-beta
    title "Vela-Research/think-reason-learn 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-24 22 → 2026-12-23 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `34f3ea88d811` · [字段定义](../../DATASET.md)*
