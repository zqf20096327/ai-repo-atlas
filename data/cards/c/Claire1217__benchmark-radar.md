# Claire1217/benchmark-radar

⭐ 17 · HTML · 推送 2026-12-27 · [GitHub](https://github.com/Claire1217/benchmark-radar) · [官网](https://benchmark-radar.com) · 组织维护

**面向 AI 研究者的日更基准测试追踪与检索库**

Benchmark Radar 是一个日更的 AI 基准测试追踪器与可检索基准库，为 benchmark-radar.com 提供数据。它从 arXiv、GitHub、Hugging Face、OpenReview 每日发现新发布基准，去重后经语义审查，记录关联论文、代码与数据集；按注意力信号（HF votes、GitHub stars、数据集下载）对基准排名，生成 Awesome AI Benchmarks 目录，并提供面向 Agent 的 CLI 以 JSON 返回查询结果。声明自身是发现索引而非质量背书或排行榜；仓库尚未选定开源许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日从 arXiv/GitHub/Hugging Face/OpenReview 发现并去重新基准
- 按可观测注意力信号（HF votes、GitHub stars、下载量）排名
- 4,701 条库记录按能力与领域分类组织
- 提供返回 JSON 的 benchmark-reader CLI 供 Agent 查询

## 适用场景

- 查找某领域最新发布的评测基准
- 查看基准发布后的社区采用趋势
- 让 Agent 通过 CLI 检索基准使用证据与日更列表

## 场景标签

`模型评测` `精选清单` · 领域:评测与运维

## 证据(README 行号)

> L3:  Benchmark Radar is the official daily-updated AI benchmark tracker and searchable benchmark library. This GitHub re
> L59: Daily release discovery checks arXiv, GitHub, Hugging Face, and OpenReview, then deduplicates candidates before sem
> L61: Daily updates preserve real observation dates. Benchmark Radar does not invent historical attention or adoption. It

## 星数曲线

```mermaid
xychart-beta
    title "Claire1217/benchmark-radar 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-17", "2026-12-27", "2026-12-28"]
    y-axis "stars" 11 --> 18
    line [12, 15, 16, 17, 16, 17, 17]
```

2026-11-29 12 → 2026-12-28 17（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `24c736b9d755` · [字段定义](../../DATASET.md)*
