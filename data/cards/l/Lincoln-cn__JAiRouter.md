# Lincoln-cn/JAiRouter

⭐ 30 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Lincoln-cn/JAiRouter) · [官网](https://jairouter.com/) · 个人维护 · 中文 README

**面向 JVM 团队的自托管 LLM 网关：统一入口管理多模型后端**

以 Java + Spring Boot 实现的自托管 AI 模型网关，在已运行的模型服务（Ollama、vLLM、GPUStack、Xinference、LocalAI）及云端 API 前提供单一 OpenAI 兼容端点。客户端仅改 base_url 即可沿用 OpenAI SDK、LangChain、LlamaIndex 代码。网关层提供 8 种负载均衡策略、熔断与跨实例故障转移、限流、配额、RBAC（79 个权限码、7 个内置角色）、调用审计与 55 页 Web 控制台，配置可热更新。定位中小规模部署，非通用代理，无 SaaS 形态；生产模式强制要求 JWT 密钥与管理员密码否则拒绝启动。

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

- 单一 OpenAI 兼容端点接入 Ollama/vLLM/GPUStack/Xinference/LocalAI 与 OpenAI/Anthropic/Gemini 云端模型
- 8 种负载均衡策略、实例级熔断与请求级跨实例故障转移
- RBAC（79 权限码、7 角色）、PII 脱敏、AES-256-GCM 加密调用记录与审计日志
- 55 页 Web 控制台支持运行时热更新配置，中英双语

## 适用场景

- 为自托管推理集群提供统一入口并做权限与审计管控
- 多后端 LLM 部署中实现自动故障转移与负载均衡
- 按 API key/IP/租户维度做限流与配额管理
- 企业内部集中治理调用日志、脱敏与留存策略

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L56: JAiRouter is a **self-hosted AI model gateway**. It puts one OpenAI-compatible endpoint in front of
> L8:  Routing · load balancing · rate limiting · circuit breaking · failover · RBAC · audit · visual console

## 星数曲线

```mermaid
xychart-beta
    title "Lincoln-cn/JAiRouter 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-18", "2026-12-20", "2026-12-22", "2027-01-02"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 28, 29, 30, 30]
```

2026-12-04 27 → 2027-01-02 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `628afcaf6f6b` · [字段定义](../../DATASET.md)*
