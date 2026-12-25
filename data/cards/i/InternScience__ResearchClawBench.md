# InternScience/ResearchClawBench

⭐ 292 · Jupyter Notebook · MIT · 推送 2026-12-22 · [GitHub](https://github.com/InternScience/ResearchClawBench) · [官网](https://internscience.github.io/ResearchClawBench-Home/) · 组织维护

**评测 AI agent 独立完成科研任务能力的基准**

ResearchClawBench 是一个面向自动化科研的 agent 基准：给定由已发表论文整理出的科学工作区与任务指令，评测 AI coding agent 能否独立完成从数据探索、编写分析代码到产出研究报告的完整科研流程，再由 LLM 依据专家标注的加权 rubric（checklist）对照原论文评分。内置支持 Claude Code、Codex CLI、OpenClaw、ResearchClaw 等 agent，允许一行配置接入自定义 agent；提供实时流式 Web UI 与 rcb-eval 命令行评测工作流，结果发布在排行榜，任务通过 Hugging Face 提交。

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

- 40 个真实科研任务，覆盖 10 个学科，数据集来自已发表论文并由领域专家标注
- 两阶段流程：自主研究 + 同行评审式评分，50 分表示复现原论文、70+ 表示超越
- Agent 无关设计：内置 Claude Code、Codex CLI、OpenClaw 等，自定义 agent 一行接入
- 轻量依赖：Flask + 原生 JS 的实时流式 UI

## 适用场景

- 衡量 AI agent 在真实科研任务上的独立研究能力
- 为自研科研 agent 提交结果并与其他 agent 对比
- 按学科与 rubric 细项分析 agent 产出的研究报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: ResearchClawBench is a benchmark that measures whether AI coding agents can **independently conduct scientific rese
> L47: - **Agent-agnostic.** Ships with built-in support for Claude Code, Codex CLI, ARIS Codex, OpenClaw, Nanobot, EvoSci

## 星数曲线

```mermaid
xychart-beta
    title "InternScience/ResearchClawBench 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 281 --> 293
    line [282, 283, 284, 285, 286, 287, 289, 290, 292, 292]
```

2026-11-26 282 → 2026-12-25 292（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `5b49184c758f` · [字段定义](../../DATASET.md)*
