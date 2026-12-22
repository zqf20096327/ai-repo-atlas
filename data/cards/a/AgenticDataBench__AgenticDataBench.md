# AgenticDataBench/AgenticDataBench

⭐ 46 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/AgenticDataBench/AgenticDataBench) · [官网](https://agenticdatabench.github.io) · 组织维护 · 中文 README

**评测数据 agent 的基准：15 领域任务与细粒度技能标签**

AgenticDataBench 是一个用于评测基于 LLM 的数据 agent 的基准，覆盖真实世界数据科学工作流的自动化任务。它提供 15 个领域（含 B2B 金融科技场景）的 344 个任务（246 公开 DevSet + 98 私有 TestSet），附真实标注与技能级细粒度评估；任务由真实任务与生成器合成任务组合而成，并附带从大规模任务方案中提取的可复用技能聚类。用户可本地运行官方评测器并提交结果进入排行榜。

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

- 覆盖 15 个领域的数据 agent 评测任务与 ground-truth 标注
- 技能级细粒度性能评估（skill_cluster）与任务生成器（generator）
- 支持社区提交：本地评测结果文件或私有测试集代码沙箱执行
- 排行榜初始结果覆盖多模型与多 agent 框架

## 适用场景

- 评测我自己开发的数据分析 agent 在真实任务上的表现
- 查看各模型与 agent 框架在数据科学任务上的排行榜结果
- 复用其技能聚类和任务生成器构建自己的评测任务

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: AgenticDataBench is a comprehensive benchmark for evaluating LLM-based data agents that automate real-world data sci
> L13: AgenticDataBench enables detailed evaluation of data agents, offering both overall accuracy and fine-grained, skill

## 星数曲线

```mermaid
xychart-beta
    title "AgenticDataBench/AgenticDataBench 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-22"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-16 46 → 2026-12-22 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `154871f3740f` · [字段定义](../../DATASET.md)*
