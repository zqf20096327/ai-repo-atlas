# InternScience/ResearchClawBench

⭐ 290 · Jupyter Notebook · MIT · 推送 2026-12-22 · [GitHub](https://github.com/InternScience/ResearchClawBench) · [官网](https://internscience.github.io/ResearchClawBench-Home/) · 组织维护

**评测 AI agent 独立完成科研任务的基准（40 任务）**

ResearchClawBench 是一个衡量 AI coding agent 能否独立完成科学研究的基准：agent 在给定数据与任务说明的沙箱工作区中自主写代码、绘图并产出研究报告，随后由 LLM 评审按专家标注的加权 rubric（含文本与图像判据）对照原论文逐项打分。覆盖 10 个学科 40 个真实任务，内置 Claude Code、Codex CLI、OpenClaw 等多种 agent 支持，并提供 Flask + 原生 JS 的实时流式界面与排行榜。前端依赖较轻。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段流水线：自主科研 + 同行评审式 LLM 评分
- 40 个来自已发表论文的真实任务，专家标注 rubric 与数据集
- 内置支持 Claude Code、Codex CLI、OpenClaw、ResearchClaw 等多种 agent
- 50 分=复现论文，70 分以上=超越论文

## 适用场景

- 测评自己的 agent 在真实科研任务上的自主研究能力
- 为实验室筛选适合自动化科研的 agent 与 LLM 组合
- 向社区提交任务与结果参与排行榜

## 场景标签

`编码 Agent` `模型评测` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L18: ResearchClawBench is a benchmark that measures whether AI coding agents can **independently conduct scientific rese
> L47: - **Agent-agnostic.** Ships with built-in support for Claude Code, Codex CLI, ARIS Codex, OpenClaw, Nanobot, EvoSci
> L114: ResearchClawBench operates in two distinct stages:

## 星数曲线

```mermaid
xychart-beta
    title "InternScience/ResearchClawBench 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 281 --> 291
    line [282, 283, 284, 285, 286, 287, 289, 290, 290]
```

2026-11-24 282 → 2026-12-23 290（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d47e3272521f` · [字段定义](../../DATASET.md)*
