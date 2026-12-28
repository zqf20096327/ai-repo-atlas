# Lincoln-cn/JAiRouter

⭐ 30 · Java · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Lincoln-cn/JAiRouter) · [官网](https://jairouter.com/) · 个人维护 · 中文 README

**给 JVM/Spring Boot 团队的自托管 LLM 网关，统一接入多模型后端**

以 Java + Spring Boot 实现的自托管 AI 模型网关，在 Ollama、vLLM、GPUStack、Xinference、LocalAI 及 OpenAI/Anthropic/Gemini 等云模型前提供单一 OpenAI 兼容端点；叠加八种负载均衡策略、四种限流器、实例级熔断与跨实例 failover、JWT+API key 的 RBAC（7 角色/79 权限码）、三级调用历史与脱敏、Prometheus/OpenTelemetry 可观测性，并提供 55 页 Web 控制台支持热更新配置。提供 Docker 镜像与 jar 两种运行方式，生产环境启动强制校验 JWT 密钥与管理员密码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 OpenAI 兼容端点接入 7 类服务（chat/embedding/rerank/语音/图像）
- 八种负载均衡策略与实例级熔断、跨实例 failover
- RBAC（7 角色、79 权限码）、API key 细粒度授权与审计日志
- 生产启动安全门：弱密钥或默认密码拒绝启动

## 适用场景

- 为自托管推理集群提供统一入口与权限/审计层
- Spring Boot 团队复用现有 JVM 运维体系管理模型流量
- 多副本部署下做分布式限流、配额与共享状态
- 在不改客户端代码的情况下切换或切换模型后端

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L56: JAiRouter is a **self-hosted AI model gateway**. It puts one OpenAI-compatible endpoint in front of
> L62: limiting, circuit breaking with failover to a *different* healthy instance, RBAC, audit logging,
> L8:  Routing · load balancing · rate limiting · circuit breaking · failover · RBAC · audit · visual console

## 星数曲线

```mermaid
xychart-beta
    title "Lincoln-cn/JAiRouter 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-09", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-28"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 28, 29, 30, 30]
```

2026-11-29 27 → 2026-12-28 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2fe145dc18f4` · [字段定义](../../DATASET.md)*
