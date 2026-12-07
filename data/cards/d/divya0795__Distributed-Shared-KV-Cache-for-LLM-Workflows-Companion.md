# divya0795/Distributed-Shared-KV-Cache-for-LLM-Workflows-Companion

⭐ 73 · Python · NOASSERTION · 推送 2026-06-19 · [GitHub](https://github.com/divya0795/Distributed-Shared-KV-Cache-for-LLM-Workflows-Companion) · 个人维护

**面向调研论文的机器可读配套数据档案（证据矩阵+检索日志）**

该仓库为论文《A Distributed Shared KV-Cache Layer for Agentic LLM Workflows》提供机器可读配套材料：包含 54 个系统在 5 个分类轴上的完整证据矩阵（evidence_matrix.csv）、记录 12 条查询与 PRISMA 流程各阶段数据的检索审计日志（search_log.csv），以及 kvbench 追踪一致性校验契约。数据在 Zenodo 以概念 DOI 永久存档，并提供基于 Python 3.8+ 标准库的校验与重放脚本。面向需要复现或核查该调研分类结果的读者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 54 系统 × 5 分类轴的完整证据矩阵 CSV
- 12 条查询的检索审计日志及 PRISMA 各阶段计数
- kvbench trace 一致性校验与 CPU 重放脚本
- 仅依赖 Python 3.8+ 标准库，无第三方包

## 适用场景

- 核查论文分类表背后的完整数据
- 按 schema 校验 kvbench 追踪格式
- 引用 Zenodo DOI 获取稳定版本的数据集

## 场景标签

 · 领域:科研/LLM 推理基础设施调研

## 证据(README 行号)

> L3: Machine-readable artefacts for the survey **"A Distributed Shared KV-Cache Layer
> L15: - `evidence_matrix.csv` — the full classification underlying the manuscript's
> L18: - `search_log.csv` — the 12 queries (arXiv, ACM DL, IEEE Xplore, venue

## 星数曲线

```mermaid
xychart-beta
    title "divya0795/Distributed-Shared-KV-Cache-for-LLM-Workflows-Companion 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 70 --> 74
    line [71, 73, 73]
```

2026-12-04 71 → 2026-12-07 73（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `34f2ce941411` · [字段定义](../../DATASET.md)*
