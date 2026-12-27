# Leeroo-AI/kapso

⭐ 232 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Leeroo-AI/kapso) · [官网](https://docs.leeroo.com/docs) · 组织维护

**给开发者的实验引擎：跑实验、部署最优解、沉淀经验库**

Kapso 是 Leeroo 开源的自动化实验引擎：从领域 harness 出发，给定目标与成功标准后运行实验树（提出假设、实现并验证），将最优解部署到目标栈，并把每次运行的结果以带 credence 分数和适用边界的 lesson 形式存入经验库。推理通过 coding-agent CLI（Claude Code/Codex）执行，无直接 API 回退；以 Python 包发布于 PyPI，带 CLI 与 Claude Code/Codex 插件。依赖 Node.js 与已登录的 agent CLI，部分功能（Weaviate/Neo4j 索引、部署目标）为可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实验树机制：假设提出、分支实现、指纹化验证器核验
- 经验库学习：每条 lesson 带可信度分数、适用边界与 A/B 重建验证
- 部署适配：支持 docker/modal/bentoml/langgraph/local 目标
- 以 Claude Code/Codex 插件与 CLI 两种方式接入

## 适用场景

- 在 Kaggle 类 ML 竞赛任务上自动化跑实验并提交
- 把训练好的最优方案自动部署到本地或云端运行时
- 为团队领域积累可复用的实验经验库（harness + lessons）

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L47: Kapso is an open-source engine that runs experiments, deploys the best solution, and learns from every run. It star
> L53: Over time the domain harness carries a bank of lessons: the experimented best practices of that environment. Kapso 
> L84: **1. Prerequisites.** Kapso runs its inference through coding-agent CLIs

## 星数曲线

```mermaid
xychart-beta
    title "Leeroo-AI/kapso 星数(近 16 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 122 --> 243
    line [134, 136, 132, 139, 153, 213, 218, 222, 227, 229, 230, 231, 233, 231, 232, 232]
```

2026-10-30 134 → 2026-12-27 232（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `05d4bd0d0ff6` · [字段定义](../../DATASET.md)*
