# mrconter1/PullRequestBenchmark

⭐ 13 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/mrconter1/PullRequestBenchmark) · 个人维护

**用真实 PR 审批决策评估 LLM 代码评审能力的基准**

一个早期未完成的基准项目：从公开 GitHub 项目手工挑选 15 个已被批准或拒绝的复杂 PR（含拒绝原因标注），让 LLM 阅读完整 Git 历史、PR 标题描述与变更集后输出 approve/reject 的二元决策，以人工标注为参照评估模型。运行器为基于 PyLLMs 的草稿脚本，运行前需自行填入 API key，未发布任何结果。Prompt 规模从约 12.5 万 token 到超过 4,900 万 token。MIT 许可，欢迎社区扩充数据集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 15 个手工标注 approve/reject 的真实复杂 PR 数据集
- 输入包含完整 Git 历史、PR 标题描述与变更集
- 基于 PyLLMs 的基准运行脚本（需自备 API key）
- 与 SWE-bench 的定位差异在 README 中逐项说明

## 适用场景

- 评估 LLM 在复杂代码评审上的二元判断能力
- 对比模型在不同规模 PR 场景下的表现
- 为代码评审自动化研究贡献标注数据点

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L5: PullRequestBenchmark uses binary feedback on existing, complex PRs to evaluate AI, addressing subjective challenges 
> L11: Early and unfinished (March to April 2024). The dataset in `data/dataset_entries.json` has 15 hand-picked pull requ
> L70: ## PullRequestBenchmark vs. SWE-bench

## 星数曲线

```mermaid
xychart-beta
    title "mrconter1/PullRequestBenchmark 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-16 13 → 2026-12-24 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4eda7ee1c92a` · [字段定义](../../DATASET.md)*
