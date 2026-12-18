# benchopt/benchopt

⭐ 371 · Python · BSD-3-Clause · 推送 2026-12-12 · [GitHub](https://github.com/benchopt/benchopt) · [官网](https://benchopt.github.io) · 组织维护

**为科研与 ML 社区提供可复现、可对比的基准测试框架**

benchopt 是一个用于构建可复现基准的 Python 框架：用户以一个文件添加方法或数据集，框架以相同数据和相同评分代码运行全部方法，缓存结果并生成论文用图表，支持在笔记本或集群运行。每个方法声明自身依赖，内置 seeding、重复运行与每方法独立环境等机制。典型用途包括论文方法对比、在 Codabench 上运行竞赛、维护领域参考基准；社区维护多个模板基准，另提供面向编程 agent 的 skill 与 Discord 社区支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个文件添加方法或数据集，自动重跑全部基线并缓存结果
- 相同数据与相同评分代码保证公平比较，支持 seeding、重复运行、每方法独立环境
- 一条命令安装并重跑整个比较，附交互式报告
- 支持论文基准、竞赛排行榜与领域参考基准三种场景，提供 ML/optimization 模板

## 适用场景

- 论文里把自己的方法与基线在同一数据和指标下对比并生成图表
- 组织算法竞赛，用同一评分代码对提交在隐藏测试数据上排名
- 维护领域内持续更新的参考基准，接受社区 PR 扩充方法与数据集
- 从已有论文或评测代码出发，为项目搭建一个新基准

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: **Compare AI and optimization methods, fairly and reproducibly.**
> L186: ``Benchopt`` is a continuous effort to make reproducible and transparent ML and optimization benchmarks.
> L199:  title = {Benchopt: Reproducible, efficient and collaborative optimization benchmarks},

## 星数曲线

```mermaid
xychart-beta
    title "benchopt/benchopt 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 358 --> 371
    line [360, 359, 360, 361, 363, 364, 365, 369, 370, 370]
```

2026-11-19 360 → 2026-12-18 370（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `532d849d4b28` · [字段定义](../../DATASET.md)*
