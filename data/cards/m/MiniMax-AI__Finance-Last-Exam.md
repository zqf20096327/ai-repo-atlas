# MiniMax-AI/Finance-Last-Exam

⭐ 53 · HTML · MIT · 推送 2026-12-18 · [GitHub](https://github.com/MiniMax-AI/Finance-Last-Exam) · 组织维护 · 中文 README

**评估金融 AI agent 能否通过资深从业者审查的基准**

由 MiniMax 与约 40 名资深从业者共同构建的金融 agent 评测基准：28 个长周期任务覆盖 5 个金融垂直领域与 7 个市场，每个任务配 Short/Detailed 两版 brief 与离线数据室，以 1,346 条专家撰写的原子化二值检查项（含 89 条硬性红线门槛）由盲评 3-judge 评审团离线评分。仓库公开发布 5 个场景 ×2 个 prompt 轨道共 10 个 Harbor 格式任务文件夹，任务运行依赖 harbor>=0.25.0（Linux Docker 或 macOS OrbStack）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 个长周期任务覆盖 PE/投行/资管风控/咨询/保险 5 个垂直领域
- 1,346 条专家撰写原子检查项，含 89 条硬性红线门槛
- 公开 10 个 Harbor 任务文件夹及 dataset_manifest
- 盲评跨厂商 3-judge 评审团离线评分协议

## 适用场景

- 评测金融 agent 产出的 LBO/DCF 建模等交付物质量
- 对比不同前沿模型在金融任务上的得分
- 基于公开任务文件夹复现评分流程

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L25: **Finance Last Exam (FLE)** evaluates whether frontier AI agents can produce decision-grade financial deliverables 
> L68: We release **5 open-source scenarios × 2 paired prompt tracks (`short` / `long`) = 10 standalone Harbor (`schema_ve

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/Finance-Last-Exam 星数(近 18 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 54
    line [15, 18, 19, 21, 23, 26, 27, 30, 33, 34, 35, 38, 39, 42, 44, 49, 51, 51]
```

2026-12-10 15 → 2027-01-02 51（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `60a5a269e8ea` · [字段定义](../../DATASET.md)*
