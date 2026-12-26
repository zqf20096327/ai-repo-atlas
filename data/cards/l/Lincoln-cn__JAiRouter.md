# Lincoln-cn/JAiRouter

⭐ 30 · Java · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Lincoln-cn/JAiRouter) · [官网](https://jairouter.com/) · 个人维护 · 中文 README

**为 Java/Spring Boot 团队提供自托管 LLM 网关，统一多模型后端入口**

自托管的 AI 模型网关，在已运行的模型服务器（Ollama、vLLM、GPUStack、Xinference、LocalAI）与云服务（OpenAI、Anthropic、Gemini）之前提供单个 OpenAI 兼容端点。在此之上叠加多实例负载均衡（8 种策略）、熔断与请求级故障转移、限流、配额、RBAC（79 个权限码、7 个内置角色）、审计日志、PII 脱敏、响应缓存与可观测性（Prometheus、OpenTelemetry），配置可在 Web 控制台热更新。以单个 jar 或 Docker 镜像运行，默认 H2 存储，支持 PostgreSQL 与 Redis。明确不支持多渠道转发计费（One-API/new-api 场景）与通用 L7 网关职责。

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

- 单端点接入 Ollama/vLLM/GPUStack/云模型，现有 OpenAI SDK/LangChain/LlamaIndex 代码无需改动
- 按实例熔断（开/半开/闭）与请求级跨实例故障转移
- RBAC、审计日志、PII 脱敏与三级调用历史留存（元数据/脱敏摘要/AES-256-GCM 加密全文）
- 55 页 Web 控制台支持热更新配置与多副本部署

## 适用场景

- 统一管理自托管推理集群的多个模型端点
- 在网关层为团队服务补充权限控制与调用审计
- 后端实例故障时自动切换避免请求失败

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L56: JAiRouter is a **self-hosted AI model gateway**. It puts one OpenAI-compatible endpoint in front of
> L61: It then adds the layer you would otherwise build yourself: multi-instance load balancing, rate

## 星数曲线

```mermaid
xychart-beta
    title "Lincoln-cn/JAiRouter 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-09", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-26"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 28, 29, 30, 30]
```

2026-11-27 27 → 2026-12-26 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7ee0cbc099ad` · [字段定义](../../DATASET.md)*
