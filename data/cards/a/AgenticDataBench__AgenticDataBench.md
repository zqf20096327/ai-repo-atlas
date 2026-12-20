# AgenticDataBench/AgenticDataBench

⭐ 46 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/AgenticDataBench/AgenticDataBench) · [官网](https://agenticdatabench.github.io) · 组织维护 · 中文 README

**评测 LLM 数据智能体的基准：246 公开任务覆盖 15 领域**

面向 LLM 数据智能体的评测基准，覆盖 15 个领域（含 B2B 金融科技真实用例），围绕从大规模任务方案中提取的可复用数据科学技能组织，并提供任务生成器以补充生成式任务。提供 246 个公开任务的 DevSet 本地评测与 98 个私有任务的沙箱托管评测双通道，结果可提交至排行榜（GitHub Issue 或邮箱）。附官方评估器、HuggingFace 数据集下载、技能描述文件与多 harness 运行脚本。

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

- 15 个领域、246 公开任务 + 98 私有任务的基准数据
- 技能级别的细粒度评估指标（overall + skill-level）
- 支持 Smolagents、DA-Agent、Claude Code、CodeX 等多 harness 运行
- 社区提交双通道：本地评测结果或代码归档沙箱执行

## 适用场景

- 为自研数据智能体获取可比较的基准分数并上榜
- 在公开任务集上本地运行官方评估器验证 agent 表现
- 使用任务生成器与技能聚类构建数据科学评测任务

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: AgenticDataBench is a comprehensive benchmark for evaluating LLM-based data agents that automate real-world data sci
> L13: AgenticDataBench enables detailed evaluation of data agents, offering both overall accuracy and fine-grained, skill

## 星数曲线

```mermaid
xychart-beta
    title "AgenticDataBench/AgenticDataBench 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-16 46 → 2026-12-20 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `67683d7dcc55` · [字段定义](../../DATASET.md)*
