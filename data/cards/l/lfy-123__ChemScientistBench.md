# lfy-123/ChemScientistBench

⭐ 10 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/lfy-123/ChemScientistBench) · [官网](https://lfy-123.github.io/ChemScientistBench/) · 组织维护

**面向计算化学的 AI agent 基准：40 道研究题评测**

一个评测 AI agent 能否胜任计算化学研究的基准：给出 40 道主研究题（T01–T40）与 47 道附加题，来自 18 种期刊、8 个研究主题；每题提供自主研究与方法引导两种模式，agent 需自行选择计算方法、运行化学软件并撰写可核查的研究报告。评审按 280 条评分标准打分，官方评估了 14 个 agent 并发布 960 份报告与计算证据。MIT 许可，Python 3.10+，Linux 主机需约 120 GB 安装空间，化学软件依赖本地安装与许可。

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

- 40 道主任务 ×2 模式（自主研究/方法引导）共 87 题
- MCP 工具箱：构象搜索、过渡态定位、分子动力学、光谱分析等
- 280 条评分标准与匿名报告评审流程
- 发布 960 份 agent 报告与计算证据（Hugging Face）

## 适用场景

- 测试我的 agent 在计算化学研究任务上的表现
- 对比有无研究计划引导时 agent 得分差异
- 查看已提交报告并对照评分标准核验证据

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L21: - **[Jul. 30, 2026]** We created the **ChemScientistBench** repository to develop a benchmark for evaluating AI age
> L25: **ChemScientistBench** tests whether AI agents can use computation to explain experimental observations. Given a ch
> L27: We evaluated **14 agents** on **40 research questions (T01–T40)** from 18 journals across 8 research themes. We als

## 星数曲线

```mermaid
xychart-beta
    title "lfy-123/ChemScientistBench 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2d684db53fd3` · [字段定义](../../DATASET.md)*
