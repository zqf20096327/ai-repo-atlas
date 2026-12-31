# foxminchan/BookWorm

⭐ 509 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/foxminchan/BookWorm) · [官网](https://foxminchan.github.io/BookWorm/) · 个人维护

**面向架构师与 .NET 工程师的云原生书店参考应用，演示多 Agent 集成**

以书店业务为载体的开源参考应用，用 .NET、Aspire、DDD、Vertical Slice 与 Next.js 微前端构建，演示事件驱动微服务、多 Agent AI 工作流、API 网关后的前端组合。能力表覆盖 CQRS、Saga、事件溯源、WolverineFx+Kafka、Microsoft Foundry LLM 与嵌入、MCP/A2A/AG-UI/A2UI 协议、Entra ID 认证与 OpenTelemetry 可观测性。README 声明仅供演示与参考、未按生产加固；本地运行需 mise 与 Docker，云部署需 Azure 订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Aspire 编排的微服务参考架构（DDD/VSA/CQRS/Saga/事件溯源）
- 集成 Microsoft Foundry LLM 与嵌入、Agent Framework 编排及 MCP/A2A/AG-UI/A2UI 协议
- Bun + Turborepo 的 Next.js 多 zone 微前端，目标 WCAG 2.1 AA
- TUnit/ArchUnit/Pact/Playwright BDD 测试矩阵与 EventCatalog 架构治理

## 适用场景

- 作为架构师参考有界上下文、Saga 与事件溯源的落地方式
- 作为 .NET 工程师搭建 Vertical Slice 微服务与 Aspire 编排的样板
- 学习在微服务中集成 MCP、A2A 等 Agent 协议
- 通过 GitHub Codespaces 快速打开并浏览整套架构

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: > This project is for demonstration and reference purposes only and is not hardened for production use.
> L23: BookWorm is an open-source, cloud-native bookstore reference application built with **.NET**, **Aspire**, **Domain-

## 星数曲线

```mermaid
xychart-beta
    title "foxminchan/BookWorm 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-07", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 505 --> 511
    line [506, 507, 508, 509, 510, 509, 509]
```

2026-12-02 506 → 2026-12-31 509（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7cb39d44fd70` · [字段定义](../../DATASET.md)*
