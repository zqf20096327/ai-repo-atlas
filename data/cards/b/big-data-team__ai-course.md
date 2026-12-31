# big-data-team/ai-course

⭐ 13 · Python · 推送 2026-11-20 · [GitHub](https://github.com/big-data-team/ai-course) · [官网](https://bigdatateam.org/ru/artificial-intelligence-course) · 组织维护

**AI Agents 工程师课程的作业仓库：工具/MCP 与 agent 技能练习**

服务于 Practical AI Course（AI Agents Engineer Specialization）的教学仓库，内容覆盖 AI agents 与工具/MCP、agentic coding、LLM 评估、上下文与记忆等主题，并以编程作业形式组织。环境基于 Python 3.10 与 uv 管理。HW01 要求实现日期时间解析的 MCP 工具并通过 Grader 评分；HW02 要求编写遵循 Agent Skills 标准的技能，在 Claude Code、Codex 或 OpenCode 中运行并提交运行日志，由 Grader 读取日志自动评分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HW01：实现带 tool.json 描述的 MCP 日期时间解析工具，含公开/隐藏用例评分
- HW02：编写遵循开放 Agent Skills 标准的技能，支持 Claude Code/Codex/OpenCode 三个 agent
- run.sh 在沙箱化隔离环境中运行各阶段实验并收集 log.jsonl 等运行产物
- 提供校准数据集（calibration_2024.json）供自行构建 eval

## 适用场景

- 学习如何为 agent 编写 MCP 工具与 Agent Skills 技能
- 练习在隔离沙箱中运行并评估 agent 任务
- 为 agent 技能构建基于校准数据的评测流程

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: The repository is used during the following courses:
> L4: 1. Practical AI Course: Agentic Coding & AI Agents (AI Agents Engineer Specialization)
> L6: - AI agents: tools and MCP

## 星数曲线

```mermaid
xychart-beta
    title "big-data-team/ai-course 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-31"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-02 11 → 2026-12-31 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `129f71fda84b` · [字段定义](../../DATASET.md)*
