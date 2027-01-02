# AgenticDataBench/AgenticDataBench

⭐ 47 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/AgenticDataBench/AgenticDataBench) · [官网](https://agenticdatabench.github.io) · 组织维护 · 中文 README

**面向开发者的 LLM 数据智能体评测基准（344 任务）**

用于评估基于 LLM 的数据智能体的基准，任务覆盖 15 个领域（含 B2B 金融科技场景），以可复用的数据科学技能组织细粒度标注。提供 246 个公开 DevSet 任务与官方评测器供本地运行，另保留 98 个私有测试集任务用于托管沙箱执行；社区可通过 GitHub Issue 表单或邮件提交结果上排行榜。安装通过 pip 依赖清单完成，模型调用需配置 DashScope 等 API key。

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

- 246 个公开任务 + 98 个私有测试集任务的评测划分
- 15 个领域、按数据科学技能簇组织的细粒度标注
- 官方评测器输出 overall 与逐任务两种平均分
- 提供任务生成器与技能构建工具（generator/skill_cluster）

## 适用场景

- 在本地用官方评测器跑自己的数据智能体并提交排行榜
- 按技能维度分析数据智能体的能力短板
- 用 generator 生成更多数据科学评测任务

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: AgenticDataBench is a comprehensive benchmark for evaluating LLM-based data agents that automate real-world data sci
> L25: - **DevSet Evaluation (246 public tasks)**: Run your agent locally with the official evaluator (`v1.2.4`) and submi
> L60: pip install -r testbed/requirements.txt

## 星数曲线

```mermaid
xychart-beta
    title "AgenticDataBench/AgenticDataBench 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-30", "2027-01-02"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-12-16 46 → 2027-01-02 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1c400a387e92` · [字段定义](../../DATASET.md)*
