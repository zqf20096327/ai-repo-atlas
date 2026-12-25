# AgenticDataBench/AgenticDataBench

⭐ 46 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/AgenticDataBench/AgenticDataBench) · [官网](https://agenticdatabench.github.io) · 组织维护 · 中文 README

**面向研究者的数据科学 agent 基准评测集**

用于评测基于 LLM 的数据 agent 的基准：覆盖 15 个领域的真实任务，提供细粒度 ground-truth 标签，围绕可复用的数据科学技能组织（skill_cluster），并含任务生成器（generator）。用户在本地运行官方 evaluator（v1.2.3）评测自己的 agent，可提交 DevSet（246 公开任务）结果或 TestSet（98 私有任务）代码归档上榜；排行榜已含 Qwen3.5-397B-A17B、Kimi-K2.5、Claude Sonnet 4.6 在 Smolagents、DA-Agent、Claude Code、CodeX 框架上的初始结果。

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

- 15 个领域任务，含细粒度技能级（skill-level）评测指标
- DevSet 246 个公开任务本地评测 + TestSet 98 个私有任务沙箱评测双通道提交
- 技能聚类（skill_cluster）与任务生成器（generator）可独立探索
- 数据集通过 HuggingFace 分发

## 适用场景

- 为我的数据科学 agent 争取排行榜排名
- 按技能维度分析 agent 在数据工作流各环节的表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: AgenticDataBench is a comprehensive benchmark for evaluating LLM-based data agents that automate real-world data sci
> L25: - **DevSet Evaluation (246 public tasks)**: Run your agent locally with the official evaluator (`v1.2.3`) and submi
> L39: - **Datasets**: Download from HuggingFace → `testbed/datasets/`

## 星数曲线

```mermaid
xychart-beta
    title "AgenticDataBench/AgenticDataBench 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-25"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-16 46 → 2026-12-25 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f9a13b84a5e5` · [字段定义](../../DATASET.md)*
