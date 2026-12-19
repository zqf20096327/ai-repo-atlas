# ljxpython/ai-agent-platform

⭐ 178 · Python · 推送 2026-12-19 · [GitHub](https://github.com/ljxpython/ai-agent-platform) · [官网](https://www.bilibili.com/video/BV1hFW36LEDv/) · 个人维护 · 中文 README

**企业二次开发用的 AI Agent 平台底座（LangGraph 生态）**

基于 LangGraph/LangChain 生态二次开发的企业 AI Agent 平台工程底座，分为平台控制面（FastAPI：认证鉴权、双层 RBAC、多租户隔离、审计、模型 Catalog、AI 网关预算熔断）与 Agent 运行时（LangGraph 图编排、MCP 工具装配、状态持久化）两层，通过 60 秒委托 JWT 通信。附带 Vue 3 管理控制台、独立评测中台（DeepEval 裁判与 Head-to-Head 打擂）、LightRAG 知识中台、MLflow/Langfuse 可观测栈与 Docker 沙箱工作区。内置教学、生产级调研、运维排障与评测出题/诊断等智能体及 20+ Skills。面向需要搭建私有 Agent 平台的企业开发者，供其作为模板进行二次开发。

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

- 平台治理与 Agent 运行时解耦，经 Delegation JWT 通信
- 上下文防爆体系：溢出落盘、历史折叠、Token 预算软停机
- 独立评测中台：题库、多图并发打擂、DeepEval 裁判与防偏见
- AI 网关按日/周/月 USD 预算配置与逐调用记账熔断

## 适用场景

- 拉取仓库作为模板快速搭建企业私有 Agent 平台
- 对自研 Agent 图做多轮评测、打擂与失败归因
- 统一管理多模型调用的预算、限流与链路排障

## 场景标签

`Agent 框架` `多智能体` `模型评测` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L37: 本项目为解决这一痛点而生，提供一个**可直接用于二次开发、快速搭建企业私有 AI Agent 平台**的工程底座：
> L52: |**Runtime Service**|`apps/runtime-service`|**Agent 执行引擎**：LangGraph 图注册、工具与 MCP 装配、会话调度、六大防爆中间件、评测双专家（出题/诊断）、KV Ca

## 星数曲线

```mermaid
xychart-beta
    title "ljxpython/ai-agent-platform 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 156 --> 180
    line [158, 159, 164, 166, 169, 170, 172, 174, 175, 176, 178, 178]
```

2026-11-20 158 → 2026-12-19 178（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fb0ec4022086` · [字段定义](../../DATASET.md)*
