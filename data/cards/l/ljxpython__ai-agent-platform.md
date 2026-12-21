# ljxpython/ai-agent-platform

⭐ 179 · Python · 推送 2026-12-20 · [GitHub](https://github.com/ljxpython/ai-agent-platform) · [官网](https://ljxpython.github.io/ai-agent-platform-docs/) · 个人维护 · 中文 README

**基于 LangGraph 的企业 AI Agent 平台二开底座**

一套可二次开发、用于搭建企业私有 Agent 平台的工程底座：控制面负责鉴权、多租户、模型目录与计费，执行面基于 LangGraph 做图编排、工具/MCP 装配与状态存储，两层以 60 秒委托 JWT 通信。内置上下文防爆、循环拦截、美元预算熔断、Docker 沙箱、HITL 审批、评测打擂（DeepEval）与 MLflow/Langfuse/Loki 全链路追踪。技术栈 FastAPI + Vue 3 + PostgreSQL + Redis，含教学、调研、办公等示例智能体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 控制面/执行面解耦，60s 委托 JWT 通信
- 预算上限、LoopDetection、上下文落盘折叠等运行时防护
- 评测中心支持多图并发打擂与模型裁判（DeepEval）
- 内置 20+ Skills 与多个参考智能体实现

## 适用场景

- 为企业搭建可二次开发的私有 Agent 平台
- 长耗时调研/编码任务的受控运行与断点恢复
- 多套 Agent 图的评测打擂与线上会话转 Case
- 按项目设置模型调用预算与成本看板

## 场景标签

`Agent 框架` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L37: 这个项目是一套**可直接用于二次开发、搭建企业私有 AI Agent 平台**的工程底座。针对上面这些问题，我们在架构上给出了四个直接的回答（详细设计思路见 企业级 Agent 知识库）：
> L42: - **基于主流开源生态的二开骨架**：基于 `LangGraph / LangChain` 生态，吸收了 `open-swe`、`deepagents` 与 `deer-flow` 的工程做法，预留了清晰的扩展点（自定义图、To
> L52: |**执行引擎 (`Runtime Service`)**|`apps/runtime-service`|LangGraph 图调度、工具与 MCP 装配、防爆/限流中间件、断点恢复与 SSE 保活推送|Python 3.13+ 

## 星数曲线

```mermaid
xychart-beta
    title "ljxpython/ai-agent-platform 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-21"]
    y-axis "stars" 157 --> 181
    line [159, 164, 166, 169, 170, 172, 174, 175, 176, 178, 179]
```

2026-11-22 159 → 2026-12-21 179（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `857637bb3b44` · [字段定义](../../DATASET.md)*
