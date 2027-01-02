# ljxpython/ai-agent-platform

⭐ 187 · Python · 推送 2026-12-27 · [GitHub](https://github.com/ljxpython/ai-agent-platform) · [官网](https://ljxpython.github.io/ai-agent-platform-docs/) · 个人维护 · 中文 README

**给企业团队基于 LangGraph 二次开发私有 AI Agent 平台的工程底座**

一套面向企业私有化落地的 AI Agent 平台底座，采用控制面与执行面解耦架构：Platform API 负责鉴权、多租户、RBAC、模型目录与网关预算计费，Runtime Service 由 LangGraph 状态机驱动图编排与工具调用。内置评测中心（DeepEval 打擂与门禁）、基于 LightRAG 的知识中台、Docker 沙箱工作区、W3C traceparent 全链路追踪（MLflow/Langfuse/Loki/Prometheus/Grafana），并提供上下文防爆、死循环拦截、预算熔断等运行时护栏。面向需要二次开发与自建平台的业务团队。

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

- 控制面/执行面解耦，60 秒 Delegation JWT 通信，双层 RBAC 与审计
- 评测中心支持多图并发打擂、Head-to-Head PK 与模型裁判
- 运行时护栏：上下文落盘折叠、LoopDetection 拦截、AI 网关按日/周/月预算熔断
- 内置教学样板、DeerFlow 式调研编码、平台运维助手等智能体与 20+ Skills

## 适用场景

- 为企业内部搭建私有 AI Agent 平台并按业务二次开发
- 对多个 Agent 图做定时评测与线上会话转 Case 的质量门禁
- 企业私有文档接入知识库并按项目权限做只读检索
- 对 Agent 运行做预算管控、全链路追踪与排障

## 场景标签

`Agent 框架` `多智能体` `模型评测` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L38: 这个项目是一套**可直接用于二次开发、搭建企业私有 AI Agent 平台**的工程底座。针对上面这些问题，我们在架构上给出了四个直接的回答（详细设计思路见 企业级 Agent 知识库）：
> L41: - **平台治理与 Agent 执行彻底解耦**：控制面（`platform-api`）只管登录鉴权、多租户隔离、模型目录、计费和审计；执行面（`runtime-service`）只管图编排、工具调用和状态保存。两层之间通过 60
> L53: |**执行引擎 (`Runtime Service`)**|`apps/runtime-service`|LangGraph 图调度、工具与 MCP 装配、防爆/限流中间件、断点恢复与 SSE 保活推送|Python 3.13+ 

## 星数曲线

```mermaid
xychart-beta
    title "ljxpython/ai-agent-platform 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 169 --> 188
    line [170, 172, 174, 175, 176, 178, 179, 180, 181, 182, 183, 184, 186, 187, 187]
```

2026-12-03 170 → 2027-01-02 187（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `726d95095548` · [字段定义](../../DATASET.md)*
