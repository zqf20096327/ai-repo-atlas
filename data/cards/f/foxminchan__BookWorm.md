# foxminchan/BookWorm

⭐ 509 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/foxminchan/BookWorm) · [官网](https://foxminchan.github.io/BookWorm/) · 个人维护

**面向架构师与 AI 工程师的 Agentic 微服务参考架构**

基于 .NET、Aspire、DDD、垂直切片架构与 Next.js 微前端的开源云原生书店参考应用，演示事件驱动微服务、多 Agent AI 工作流与统一 API 网关的组合方式。AI 部分集成 Microsoft Foundry 的 LLM 与 embeddings、Agent Framework 编排、MCP 工具、A2A 协议及 AG-UI/A2UI 生成式 UI，并有基于策略的 AI 治理。README 明示仅供演示与参考，未做生产加固；云部署需 Azure 订阅及 Confluent Cloud 等外部服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Aspire 编排的微服务 + DDD/垂直切片架构，含 CQRS、saga、事件溯源
- 集成 Microsoft Foundry LLM/embeddings、Agent Framework、MCP、A2A、AG-UI/A2UI 协议
- Bun + Turborepo monorepo 的 Next.js 多 zone 微前端（Storefront/Commerce/Backoffice）
- 提供 mise 任务、Docker 本地运行与 aspire deploy 一键部署到 Azure

## 适用场景

- 架构师参考 DDD 限界上下文、saga 与事件溯源的完整微服务实现
- AI 工程师学习 MCP/A2A/AG-UI 协议在微服务中的集成方式
- 本地或 Codespaces 中运行完整多 Agent 书店演示系统

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L23: BookWorm is an open-source, cloud-native bookstore reference application built with **.NET**, **Aspire**, **Domain-
> L30: - **AI and platform engineers** integrating Microsoft Foundry, Model Context Protocol (MCP), Agent-to-Agent (A2A), 
> L44: |**AI & Agent Protocols**|Microsoft Foundry LLMs and embeddings, Agent Framework orchestration, MCP tooling, A2A pr

## 星数曲线

```mermaid
xychart-beta
    title "foxminchan/BookWorm 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-07", "2026-12-24", "2026-12-26"]
    y-axis "stars" 505 --> 510
    line [506, 507, 508, 509, 509]
```

2026-11-27 506 → 2026-12-26 509（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `099e4e7ac8a6` · [字段定义](../../DATASET.md)*
