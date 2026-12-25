# alexeyjenkins/crewai

⭐ 188 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/alexeyjenkins/crewai) · [官网](https://alexeyjenkins.github.io/crewai/) · 个人维护

**面向 Windows 开发者的多 Agent 编排框架 CrewAI 参考页**

一个面向 Windows 10/11 的 CrewAI 参考页面，以访谈形式记录工作流自动化工程师的日常使用方式：通过 YAML 配置定义角色化 agent 与任务，依托任务委派机制由 manager agent 分派子任务，执行过程可在 trace 日志与 Crew Studio 可视化中逐步查看。输出为结构化 JSON 并支持顺序执行保证可审计。README 明确声明本页为独立概述，与 CrewAI 官方项目无隶属关系，行为随版本变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 角色化 agent 定义与 manager agent 任务委派机制
- 执行 trace 日志逐步查看每个任务的输出
- Crew Studio 可视化任务图，在 LLM 调用前检查结构
- 顺序执行进程保证可审计输出的顺序一致

## 适用场景

- 构建分诊工单、拉取内部 API 数据并撰写交接报告的 agent 编队
- 在编写 agent 前通过可视化任务图检查流程结构
- 调试时逐步阅读执行日志定位 agent 循环问题

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L1: Crewai - Multi-Agent Orchestration Framework on Windows 10/11
> L19: The user is a workflow automation engineer at a small logistics consultancy, three years into Crewai. They build ag
> L59: Crewai is a trademark of its respective owner. This page is an independent overview and is not affiliated with or e

## 星数曲线

```mermaid
xychart-beta
    title "alexeyjenkins/crewai 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 34 --> 202
    line [48, 188]
```

2026-12-24 48 → 2026-12-25 188（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5fb9d1fd10b2` · [字段定义](../../DATASET.md)*
