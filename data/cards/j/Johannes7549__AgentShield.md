# Johannes7549/AgentShield

⭐ 9 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/Johannes7549/AgentShield) · [官网](https://agentshield-docs.vercel.app) · 个人维护

**AI agent 工具调用的外部安全网关：签名、授权、预算与审计**

以独立网关形式在 agent 之外执行工具调用管控：每次调用由 Python/TypeScript SDK 以 Ed25519 对原始请求体签名，网关验证签名后依次执行 Go 策略引擎（缺省 deny）、预算限制、内容检测（提示注入/密钥泄露），再经适配器执行工具并写入哈希链审计日志。支持人工审批（一次性消费）、熔断器、NATS JetStream 事件管道与 MinIO 证据包。组件包含 Go 网关、NestJS 控制面、Next.js 控制台和 Python 内容分析引擎。要求 Docker Compose，LangGraph/LangChain/CrewAI/MCP 集成强制走网关，拒绝本地执行工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ed25519 签名请求与凭证吊销/轮换/暂停管理
- 确定性 allow/deny/require_approval 策略，缺省 deny
- 哈希链审计日志、NATS JetStream 事件外发、MinIO 证据包
- 请求/工具调用/token 预算与适配器失败熔断器

## 适用场景

- 为调用数据库、HTTP API、支付等真实工具的 agent 加一层外部授权与审计
- 对敏感工具调用设置人工审批与预算上限
- 在提示注入或凭证泄露场景下检测并阻断工具调用
- 以 Prometheus/Grafana 监控 agent 工具调用决策与可靠性

## 场景标签

 · 领域:LLM 基础设施/agent 安全

## 证据(README 行号)

> L21: AgentShield moves enforcement **outside the agent**. Agents sign each request; a gateway verifies it, applies polic
> L72: AgentShield is a security and reliability layer for autonomous agents. Tool calls are authenticated, authorized, an

## 星数曲线

```mermaid
xychart-beta
    title "Johannes7549/AgentShield 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-03 9 → 2026-12-05 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `5d56253a8402` · [字段定义](../../DATASET.md)*
