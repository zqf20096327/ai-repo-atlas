# foxminchan/BookWorm

⭐ 508 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/foxminchan/BookWorm) · [官网](https://foxminchan.github.io/BookWorm/) · 个人维护

**.NET/Aspire 微服务书店参考架构，演示多 Agent 集成**

一个云原生书店参考应用，用 .NET、Aspire、领域驱动设计、垂直切片架构与 Next.js 微前端构建，演示事件驱动微服务、多 Agent AI 工作流与统一 API 网关的组合方式。关键机制包括 Aspire 编排、CQRS、WolverineFx + Kafka outbox、saga 与事件溯源，AI 侧接入 Microsoft Foundry 的 LLM 与嵌入、Agent Framework 编排、MCP/A2A/AG-UI/A2UI 协议及策略式 AI 治理。README 声明仅供演示与参考，未针对生产加固；云部署需 Azure 订阅及 Confluent Cloud、SendGrid、Qdrant Cloud 连接。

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

- Aspire 编排的 DDD/垂直切片微服务架构，含 saga、事件溯源与 Kafka outbox/inbox
- 集成 Microsoft Foundry LLM 与嵌入、MCP 工具、A2A 协议及 AG-UI/A2UI 生成式 UI
- Bun + Turborepo 单仓的 Next.js 多 zone 微前端（Storefront/Commerce/Backoffice）
- TUnit、Pact、Playwright BDD 等测试矩阵与 EventCatalog 架构治理

## 适用场景

- 学习如何用 Aspire 和 DDD 组织事件驱动微服务
- 参考如何在 .NET 应用中集成 MCP 与多 Agent 工作流
- 搭建带微前端的单体网关式示例系统
- 了解 AI 治理策略在微服务中的落地方式

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L23: BookWorm is an open-source, cloud-native bookstore reference application built with **.NET**, **Aspire**, **Domain-
> L44: |**AI & Agent Protocols**|Microsoft Foundry LLMs and embeddings, Agent Framework orchestration, MCP tooling, A2A pr

## 星数曲线

```mermaid
xychart-beta
    title "foxminchan/BookWorm 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-06", "2026-12-07", "2026-12-23"]
    y-axis "stars" 505 --> 509
    line [506, 507, 508, 508]
```

2026-11-24 506 → 2026-12-23 508（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `24c6ca7a38f6` · [字段定义](../../DATASET.md)*
