# Tencent-Hunyuan/HyBioBench

⭐ 46 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/Tencent-Hunyuan/HyBioBench) · [官网](https://hy.tencent.com/research/hybiobench) · 组织维护 · 中文 README

**腾讯出品的生命科学 AI Agent 基准，19 个真实科研任务评测**

由腾讯 Hy 与腾讯 AI for Life Sciences Lab 联合开发的 Agent 基准，评测前沿 AI Agent 解决端到端生命科学研究问题的能力。包含 19 个任务、两条赛道：13 个端到端科研任务（由领域专家撰写独立参考解，通过阈值在评测前锁定为专家均值下两个标准差）与 6 个专项任务（ADMET 排序、蛋白-配体结合、遗传咨询等）。任务以开源 Harbor 容器格式打包，离线运行，每任务 8 小时时限，主指标与全部生物学子指标同时达标才算通过。目前处于分阶段发布状态，任务定义与数据构建脚本尚未放出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 19 个任务来自实验室科学家日常研究，覆盖 5 个生物学领域
- 端到端任务锚定专家参考解，阈值在评测前锁定（R-2σ）
- 任务以开源 Harbor 容器格式打包，离线运行 8 小时时限
- 已发布 7 个前沿模型、665 次有效运行的评测结果（中英博客）

## 适用场景

- 评测 AI Agent 在真实生命科学科研任务上的表现
- 比较不同前沿模型在生物信息学/药物建模任务上的能力差异
- 为生命科学评测社区提供可复现的基准任务框架（待后续开源）

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: **HyBioBench** is an agent benchmark developed jointly by **Tencent Hy** and **Tencent AI for Life Sciences Lab** to
> L11: Biology operates across a tightly coupled hierarchy of scales—from organismal systems, organs, and tissues down to 
> L65: - **Containerized Format:** All tasks are packaged in the open-source Harbor format.

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/HyBioBench 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 27 --> 47
    line [28, 32, 36, 37, 38, 40, 43, 44, 46, 46]
```

2026-12-03 28 → 2026-12-18 46（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `c88377413891` · [字段定义](../../DATASET.md)*
