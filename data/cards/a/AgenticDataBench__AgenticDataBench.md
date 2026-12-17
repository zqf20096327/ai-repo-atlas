# AgenticDataBench/AgenticDataBench

⭐ 46 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/AgenticDataBench/AgenticDataBench) · [官网](https://agenticdatabench.github.io) · 组织维护 · 中文 README

**面向数据 agent 的评测基准：15 个领域任务与细粒度技能级评估**

用于评估基于 LLM 的数据 agent 的基准，覆盖 15 个领域（含 B2B 金融科技场景），任务围绕可复用的数据科学技能组织，并提供任务生成器与技能聚类模块。提供 246 个公开 DevSet 任务供本地运行官方评估器后提交结果，另有 98 个私密测试集任务以代码归档形式沙箱执行；数据集托管于 HuggingFace，Leaderboard 记录了多个模型与 harness 的初始实验结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个领域、246 个公开任务与 98 个私密测试任务
- 技能级（skill-level）细粒度评估指标
- 提供官方评估器（v1.2）与运行脚本，支持社区提交榜单
- 附带任务生成器 generator 与技能聚类 skill_cluster 模块

## 适用场景

- 把自己开发的数据 agent 在公开 DevSet 上跑分并提交榜单
- 按技能维度分析 agent 在数据科学工作流中的表现
- 用 generator 生成任务扩充评测覆盖

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: AgenticDataBench is a comprehensive benchmark for evaluating LLM-based data agents that automate real-world data sci
> L13: AgenticDataBench enables detailed evaluation of data agents, offering both overall accuracy and fine-grained, skill
> L25: - **DevSet Evaluation (246 public tasks)**: Run your agent locally with the official evaluator (`v1.2`) and submit 

## 星数曲线

```mermaid
xychart-beta
    title "AgenticDataBench/AgenticDataBench 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-16 46 → 2026-12-17 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `caf904849de7` · [字段定义](../../DATASET.md)*
