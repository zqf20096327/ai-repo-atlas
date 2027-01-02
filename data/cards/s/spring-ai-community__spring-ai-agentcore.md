# spring-ai-community/spring-ai-agentcore

⭐ 73 · Java · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/spring-ai-community/spring-ai-agentcore) · 组织维护

**把 Amazon Bedrock AgentCore 接入 Spring AI 的集成库**

以 Spring 生态惯用模式（注解、自动配置、advisor）将 Amazon Bedrock AgentCore 能力引入 Spring AI 的开源库。模块覆盖运行时端点与 SSE 流式、身份凭据（workload token/API key/OAuth2）、x402 支付工具封装、短期与长期记忆、Playwright 浏览器、代码解释器、Web 搜索与文件存储。要求 Java 17+、Spring Boot 4.x 与 AWS 账户；支持部署到托管 AgentCore Runtime（ARM64 容器推 ECR）或独立运行于 EKS/ECS/EC2/本地。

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

- 自动配置 /invocations 与 /ping 端点，SSE 流式、健康检查与限流
- 记忆模块含短期会话历史与长期语义/偏好/摘要/情景记忆
- 浏览器（Playwright）、代码解释器、Web 搜索、x402 支付等工具模块
- 两种部署模式：托管 AgentCore Runtime 或任意环境独立运行

## 适用场景

- 在 Spring Boot 服务中以注解方式构建并部署 agent 到 AgentCore Runtime
- 为 agent 添加会话记忆与按用户隔离的凭据管理
- 给 agent 接入浏览、联网搜索与代码执行工具

## 场景标签

`Agent 记忆` `浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: An open-source library that brings Amazon Bedrock AgentCore capabilities into Spring AI through familiar patterns: a
> L13: |Runtime Starter|Auto-configures `/invocations` and `/ping` endpoints, SSE streaming, health checks, rate limiting|
> L53: The SDK supports two deployment models:

## 星数曲线

```mermaid
xychart-beta
    title "spring-ai-community/spring-ai-agentcore 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 72 --> 75
    line [74, 73, 73]
```

2026-12-04 74 → 2027-01-02 73（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9246d2187517` · [字段定义](../../DATASET.md)*
