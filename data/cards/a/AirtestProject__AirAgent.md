# AirtestProject/AirAgent

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/AirtestProject/AirAgent) · 组织维护 · 中文 README

**多智能体协作平台：编排数字员工完成多步骤任务**

开源的多智能体工作流构建与运行平台，包含 Angular 17 前端、Django 后端（会话/任务/HITL 管理）和基于 Agno 与 FastAPI 的编排服务。编排器将自然语言任务拆分为步骤，按能力委派给注册的数字 worker，独立步骤并行执行，进度经 SSE 实时流式输出。支持技能包复用、定时/周期任务、人工输入审批暂停、会话分叉。原为游戏测试设计，声明可用于任何需要多智能体协作的场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言任务拆步、按能力委派与并行编排，SSE 实时跟踪
- 注册独立部署的 Agno agent/workflow 为数字 worker 并跨任务复用
- 运行可暂停等待人工输入或审批（HITL），支持会话分叉
- 定时/周期任务与运行后自动后处理

## 适用场景

- 将需求分析、用例生成、测试执行、结果分析串成一次 QA 工作流
- 把不同专长的智能体组合在一次任务中协同产出
- 对重复性任务配置定时执行并审查运行历史

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: AirAgent is an open-source platform for building and running AirAgent workflows.
> L9: runs; an orchestration service plans work, calls agents and tools, and streams
> L49: - **Orchestrate multiple digital workers in one run.** Submit a task in natural

## 星数曲线

```mermaid
xychart-beta
    title "AirtestProject/AirAgent 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 14 --> 33
    line [15, 16, 30, 31, 32, 32]
```

2026-12-19 15 → 2027-01-01 32（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `976b4a5ab3f1` · [字段定义](../../DATASET.md)*
