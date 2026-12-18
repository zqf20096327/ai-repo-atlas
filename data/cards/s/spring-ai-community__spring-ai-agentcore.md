# spring-ai-community/spring-ai-agentcore

⭐ 74 · Java · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/spring-ai-community/spring-ai-agentcore) · 组织维护

**为 Spring 开发者接入 Amazon Bedrock AgentCore 的集成库**

面向 Spring 生态的开源 SDK，通过注解、自动配置与 advisor 组合模式把 Amazon Bedrock AgentCore 能力引入 Spring AI。模块覆盖 Runtime 端点与 SSE 流式、身份凭证（workload token/API key/OAuth 2.0）、x402 支付工具封装、短期与长期记忆、Playwright 浏览器、代码解释器、TTL 工件存储与 BOM 版本对齐。支持部署到托管 AgentCore Runtime（ARM64 容器推 ECR）或 EKS/ECS/EC2 独立运行。要求 Java 17+ 与 Spring Boot 4.x，通过 Maven Central 分发。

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

- 模块化设计：Runtime/Identity/Payments/Memory/Browser/Code Interpreter 等独立模块加 BOM
- 自动配置 /invocations 与 /ping 端点，支持 SSE 流式与健康检查
- 短期与长期记忆模块（语义、偏好、摘要、情景记忆）
- 托管 AgentCore Runtime 与独立部署两种模式，含 Terraform 基础设施示例

## 适用场景

- 在 Spring Boot 服务中构建带流式输出与会话记忆的 Agent
- 为付费 API 接入 x402 支付工具封装
- 将 Agent 以 ARM64 容器部署到 AWS 托管 Runtime
- 在应用中加入浏览器操作与 Python/JS 代码执行能力

## 场景标签

`Agent 记忆` `浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: An open-source library that brings Amazon Bedrock AgentCore capabilities into Spring AI through familiar patterns: a
> L13: |Runtime Starter|Auto-configures `/invocations` and `/ping` endpoints, SSE streaming, health checks, rate limiting|

## 星数曲线

```mermaid
xychart-beta
    title "spring-ai-community/spring-ai-agentcore 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-11-28", "2026-12-18"]
    y-axis "stars" 71 --> 75
    line [72, 73, 74, 74]
```

2026-11-19 72 → 2026-12-18 74（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `40c29d4f1071` · [字段定义](../../DATASET.md)*
