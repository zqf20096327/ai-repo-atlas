# ljxpython/ai-agent-platform

⭐ 174 · Python · 推送 2026-12-05 · [GitHub](https://github.com/ljxpython/ai-agent-platform) · [官网](https://www.bilibili.com/video/BV1hFW36LEDv/) · 个人维护 · 中文 README

**给企业团队的开箱即用 AI Agent 平台二次开发底座**

基于 LangGraph/LangChain 生态的 AI Agent 平台工程底座，定位为可直接二次开发、搭建企业私有 Agent 平台的模板。控制面提供认证鉴权、双层 RBAC、多租户隔离、模型 Catalog 与预算熔断；运行面以 LangGraph 状态机驱动 Agent，内置上下文防爆、Token 预算停机、Docker 沙箱、HITL 审批与状态持久化；另含 LightRAG 知识中台、MLflow/Langfuse 可观测与独立评测模块。技术栈 FastAPI + Vue 3 + PostgreSQL + Redis。README 未含安装步骤细节（快速开始为目录链接）。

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

- 平台治理与 Agent 运行时解耦，60 秒 Delegation JWT 受管通信
- 内置多类 Agent：教学 demo、DeerFlow 生产级、运维排障助手、评测双专家
- 上下文防爆体系：Spill-to-Disk、历史工具折叠、Head+Tail 截断
- AI 网关 USD 预算控制与逐调用记账熔断

## 适用场景

- 企业搭建自有垂直业务的 Agent 平台
- 需要多租户权限与审计的 Agent 落地
- 对 Agent 运行做评测、归因与可观测监控

## 场景标签

`Agent 框架` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L37: 本项目为解决这一痛点而生，提供一个**可直接用于二次开发、快速搭建企业私有 AI Agent 平台**的工程底座：
> L40: - **拥抱主流开源生态，不造封闭轮子**：全面基于 `LangGraph / LangChain` 系列生态设计，深度吸收 `open-swe`、`deepagents` 与 `deer-flow` 的工程思想，原生支持复杂图编
> L52: |**Runtime Service**|`apps/runtime-service`|**Agent 执行引擎**：LangGraph 图注册、工具与 MCP 装配、会话调度、六大防爆中间件、评测双专家（出题/诊断）、KV Ca

## 星数曲线

```mermaid
xychart-beta
    title "ljxpython/ai-agent-platform 星数(近 14 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 143 --> 176
    line [145, 152, 154, 155, 156, 158, 159, 164, 166, 169, 170, 172, 174, 174]
```

2026-11-06 145 → 2026-12-06 174（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `e864d0ceb3ec` · [字段定义](../../DATASET.md)*
