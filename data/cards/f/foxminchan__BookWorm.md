# foxminchan/BookWorm

⭐ 508 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/foxminchan/BookWorm) · [官网](https://foxminchan.github.io/BookWorm/) · 个人维护

**面向开发者的 .NET Aspire 多智能体应用参考架构**

以在线书店为业务载体的云原生参考架构，用于演示如何用 .NET Aspire 构建带 AI 集成的微服务应用：DDD 与 VSA 架构、gRPC 服务间通信、saga/事件溯源/outbox 等微服务模式、Entra ID 认证、Next.js 微前端店面与后台。AI 部分使用 Microsoft Foundry 提供 LLM 与嵌入，经 Agent Framework 编排多智能体，并接入 MCP、A2A、AG-UI、A2UI 协议。README 声明仅供演示，未达到生产可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多智能体编排与 MCP/A2A/AG-UI/A2UI 协议集成
- Aspire 微服务 + DDD/CQRS + 事件溯源等微服务模式
- Next.js 多区域微前端（店面与后台）与 WCAG 2.1 AA 目标
- 提供 GitHub Codespaces 入口与 mise 任务化工作流

## 适用场景

- 学习如何用 Aspire 组织带 AI 代理的微服务架构
- 参考多协议（MCP/A2A/AG-UI）智能体集成方式
- 作为 DDD/VSA 微服务工程实践的示例代码库

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L23:  ⭐ BookWorm showcases Aspire in a cloud-native application with AI integration. Built with DDD and VSA, it features
> L47:  - [x] Orchestrated multi-agent workflows using Agent Framework
> L48:  - [x] Standardized AI tooling with Model Context Protocol (MCP)

## 星数曲线

```mermaid
xychart-beta
    title "foxminchan/BookWorm 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-06", "2026-12-07", "2026-12-19"]
    y-axis "stars" 505 --> 509
    line [508, 506, 507, 508, 508]
```

2026-11-20 508 → 2026-12-19 508（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2362ec2ab32b` · [字段定义](../../DATASET.md)*
