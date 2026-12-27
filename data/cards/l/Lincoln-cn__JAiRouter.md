# Lincoln-cn/JAiRouter

⭐ 30 · Java · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Lincoln-cn/JAiRouter) · [官网](https://jairouter.com/) · 个人维护 · 中文 README

**面向 Java/Spring Boot 团队的自托管 LLM 网关**

自托管的 AI 模型网关：在多个模型后端（Ollama、vLLM、GPUStack、Xinference、LocalAI 及 OpenAI/Claude/Gemini 等云服务）前提供统一 OpenAI 兼容端点，现有 OpenAI SDK/LangChain/LlamaIndex 代码只需改 base_url 即可接入。网关层提供 8 种负载均衡策略、熔断与请求级故障转移、4 种限流器、PII 脱敏、AES 加密存储的调用历史、RBAC（7 种内置角色、79 个权限码）、审计日志与 55 页可视化控制台，配置支持不重启热更新。定位为中小规模部署的 JVM 技术栈网关，不支持多渠道转发计费或通用 L7 网关用途。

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

- 统一 OpenAI 兼容端点，覆盖 7 种服务类型（chat/embedding/rerank/语音/图像）
- 8 种负载均衡策略与请求级 failover，可热更新配置
- RBAC 7 种内置角色、79 个权限码，配审计日志与调用历史
- PII 脱敏与 AES-256-GCM 加密的记录治理

## 适用场景

- 为团队自建的推理集群加统一入口和权限审计
- 把分散的模型后端收敛成一个 OpenAI 兼容 API
- Spring Boot 团队用熟悉的技术栈部署网关并接入 Prometheus 监控

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L56: JAiRouter is a **self-hosted AI model gateway**. It puts one OpenAI-compatible endpoint in front of
> L61: It then adds the layer you would otherwise build yourself: multi-instance load balancing, rate
> L63: record governance and observability — all configurable at runtime from a web console, without

## 星数曲线

```mermaid
xychart-beta
    title "Lincoln-cn/JAiRouter 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-09", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-27"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 28, 29, 30, 30]
```

2026-11-28 27 → 2026-12-27 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2666402cc627` · [字段定义](../../DATASET.md)*
