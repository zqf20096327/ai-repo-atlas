# spring-ai-community/spring-ai-agentcore

⭐ 74 · Java · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/spring-ai-community/spring-ai-agentcore) · 组织维护

**将 Amazon Bedrock AgentCore 接入 Spring AI 的 Java SDK**

面向 Spring AI 开发者的集成库，通过注解、自动配置与 advisor 模式提供 Amazon Bedrock AgentCore 能力。按模块组织：Runtime Starter（自动配置 /invocations 与 /ping 端点、SSE 流式、限流）、Identity（workload token、API key、OAuth 2.0）、Payments（x402 付费工具）、Memory（短期与长期记忆）、Browser（Playwright 网页交互）、Code Interpreter、Artifact Store 等。通过 Maven Central 分发 BOM 统一版本，要求 Java 17+ 与 Spring Boot 4.x 及 AWS 账户，部署为 ARM64 容器到 AgentCore Runtime 或独立运行于 EKS/ECS/EC2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化集成 AgentCore Runtime/Identity/Payments/Memory/Browser/Code Interpreter 等 8 个模块
- Maven Central BOM 统一各模块版本
- 支持 AgentCore Runtime 托管与 Standalone 两种部署模型
- examples/ 提供 terraform 基础设施即代码（IAM 与 OAuth2 认证）

## 适用场景

- 在 Spring Boot 应用中构建带记忆、浏览与代码执行能力的 agent
- 将 agent 打包为 ARM64 容器部署到 AgentCore Runtime（缩放到零、按用量计费）
- 为付费 x402 API 工具接入支付包装器
- 在 EKS/ECS/EC2 或本地独立使用各模块

## 场景标签

`Agent 框架` `Agent 记忆` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: An open-source library that brings Amazon Bedrock AgentCore capabilities into Spring AI through familiar patterns: a
> L13: |Runtime Starter|Auto-configures `/invocations` and `/ping` endpoints, SSE streaming, health checks, rate limiting|

## 星数曲线

```mermaid
xychart-beta
    title "spring-ai-community/spring-ai-agentcore 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-27", "2026-11-28", "2026-12-07"]
    y-axis "stars" 69 --> 75
    line [70, 72, 73, 74, 74]
```

2026-11-07 70 → 2026-12-07 74（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `38372a13d518` · [字段定义](../../DATASET.md)*
