# csinva/agentic-imodels

⭐ 15 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/csinva/agentic-imodels) · [官网](https://arxiv.org/abs/2605.03808) · 组织维护

**面向 agent 的可解释回归模型库，由编码 agent 自动演化生成**

包含 10 个 scikit-learn 兼容的回归器，其字符串表示面向 LLM 阅读优化，以 agent 可解释性（LLM 评分测试通过率）与预测性能（RMSE）双指标做 Pareto 评估。仓库同时提供 agentic 演化循环：固定评估 harness、agent 提示 program.md 与单文件模型代码，编码 agent（Claude/Codex）逐迭代编辑提交并记录结果。通过 git clone + uv 安装，另含泛化实验与 BLADE 端到端评测目录，附 NeurIPS 2026 论文源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个 BaseEstimator+RegressorMixin 兼容回归器，可入 Pipeline/GridSearchCV
- 双指标评估：RMSE 排名与 157 项 LLM 评分可解释性测试
- Claude 与 Codex 两套 agentic 演化循环（evolve/ 与 evolve_codex/）
- 模型字符串表示专为 agent 阅读设计，区分 display-predict 解耦与 honest 两类

## 适用场景

- 在数据科学 agent 项目中接入 agent 可读的可解释回归模型
- 复现或运行 agent 自动演化 ML 模型的实验循环
- 研究预测性能与 agent 可解释性的权衡

## 场景标签

`编码 Agent` `模型评测` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L14: We built a library of 10 `scikit-learn`-compatible regressors whose string representations are explicitly optimized
> L55: The agent edits `evolve/interpretable_regressor.py` in a loop, commits each attempt, and logs to `evolve/results/ov

## 星数曲线

```mermaid
xychart-beta
    title "csinva/agentic-imodels 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `59d04a8b6161` · [字段定义](../../DATASET.md)*
