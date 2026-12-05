# InternScience/ResearchClawBench

⭐ 285 · Jupyter Notebook · MIT · 推送 2026-12-01 · [GitHub](https://github.com/InternScience/ResearchClawBench) · [官网](https://internscience.github.io/ResearchClawBench-Home/) · 组织维护

**评测 AI agent 能否独立完成科学研究的基准（40 任务）**

ResearchClawBench 是一个评测 AI coding agent 自主科研能力的基准：从 10 个学科的已发表论文中构建 40 个任务，每个任务提供含原始数据的工作区与专家设计的评分量表（rubric/checklist）。流程分两阶段：agent 在沙盒工作区内自主探索数据、写代码、产出研究报告；随后由 LLM 评审对照原论文按文本与图像双模式逐项打分，50 分为复现原论文、70 分以上为超越。内置 Claude Code、Codex CLI、OpenClaw、ResearchClaw 等多个 agent 支持，并提供 Flask + vanilla JS 的实时流式界面与排行榜。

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

- 40 个来自已发表论文的真实科研任务，覆盖 10 个学科
- 两阶段流水线：自主研究 + 同行评审式 LLM 评分
- 细粒度评分量表，含文本与图像（多模态）两类判据
- 内置 Claude Code、Codex CLI、OpenClaw 等多种 agent，支持一行接入自定义 agent

## 适用场景

- 测试自己的科研 agent 在真实论文任务上的复现与超越能力
- 以统一工作流对比不同 LLM 在同一科研任务下的表现
- 获取各 agent 的排行榜分数、运行时间与成本估计

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L18: ResearchClawBench is a benchmark that measures whether AI coding agents can **independently conduct scientific rese
> L29:  🤖 Multi-Agent Support Claude Code, Codex CLI, OpenClaw, ResearchClaw, ... & custom agents
> L47: - **Agent-agnostic.** Ships with built-in support for Claude Code, Codex CLI, ARIS Codex, OpenClaw, Nanobot, EvoSci

## 星数曲线

```mermaid
xychart-beta
    title "InternScience/ResearchClawBench 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 271 --> 286
    line [275, 272, 277, 279, 280, 282, 283, 284, 285, 285]
```

2026-11-02 275 → 2026-12-05 285（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a349faa1b47b` · [字段定义](../../DATASET.md)*
