# jgyasu/skscout

⭐ 12 · Python · BSD-3-Clause · 推送 2026-12-26 · [GitHub](https://github.com/jgyasu/skscout) · [官网](https://skscout.readthedocs.io) · 个人维护

**面向 scikit-learn 用户的 LLM 驱动模型搜索工具**

skscout 是一个 Python 库：用户在 estimator 上调用 fit，LLM 依据列名、类型与统计摘要（不读取数据行本身）提出候选模型 blueprint，经交叉验证打分后迭代改进，最终返回最佳模型为 scikit-learn 兼容 estimator 或 pipeline。迭代次数与候选数量可通过 n_iterations、n_blueprints 按时间/算力预算调整；LLM 回答仅用于构造已知 estimator，不执行任意代码。默认经 litellm 接入多数 LLM 提供方，也可自写 LLM 函数替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 自动提出、测试并迭代改进模型 blueprint
- 返回 scikit-learn 兼容 estimator 或 pipeline
- LLM 仅读取列名/类型/统计摘要，不接触数据行
- LLM 输出仅构造已知 estimator，不运行任意代码

## 适用场景

- 不想手动网格搜索时让 LLM 替我选模型和超参
- 在隐私敏感数据上做自动化模型搜索（行数据不出本地）
- 用本地 LLM（Ollama）跑自动化实验

## 场景标签

 · 领域:机器学习/AutoML

## 证据(README 行号)

> L5:  LLM-driven scouting for scikit-learn and compatible estimators.
> L7: skscout finds estimators for your data. You call `fit` on an skscout estimator, and a language model does what you w

## 星数曲线

```mermaid
xychart-beta
    title "jgyasu/skscout 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 6 --> 13
    line [7, 12, 12]
```

2026-12-27 7 → 2027-01-02 12（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `94465d890135` · [字段定义](../../DATASET.md)*
