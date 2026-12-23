# Lincoln-cn/JAiRouter

⭐ 30 · Java · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Lincoln-cn/JAiRouter) · [官网](https://jairouter.com/) · 个人维护 · 中文 README

**面向 Java/Spring Boot 团队的自托管 LLM 网关**

JAiRouter 是一个自托管 AI 模型网关，在 Ollama、vLLM、GPUStack、Xinference、LocalAI 及 OpenAI、Anthropic、Gemini 等后端前提供统一的 OpenAI 兼容端点，支持 chat、embedding、rerank、语音、图像等七类服务。核心机制包括八种负载均衡策略、实例级熔断与请求级故障转移、限流与配额、JWT/API key 与 RBAC（7 角色 79 权限码）、PII 脱敏与三级调用历史留存、Web 控制台热更新配置。定位为中小规模部署的可运维网关，非通用代理，无 SaaS 形态。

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

- 一个 OpenAI 兼容端点接入 Ollama/vLLM/GPUStack 等多后端，客户端仅改 base_url
- 八种负载均衡策略、实例级熔断与请求级跨实例故障转移
- RBAC（7 角色、79 权限码）、审计日志、PII 脱敏与 AES-256-GCM 加密留存
- 55 页 Web 控制台支持配置热更新，无需重启进程

## 适用场景

- 为团队自建推理集群提供统一 API 入口与权限/审计层
- 管理多个模型后端实例并实现自动故障转移
- 对出站请求与调用历史做 PII 脱敏与留存治理
- 在 JVM 技术栈内以单 jar/单镜像部署模型网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L56: JAiRouter is a **self-hosted AI model gateway**. It puts one OpenAI-compatible endpoint in front of
> L63: record governance and observability — all configurable at runtime from a web console, without

## 星数曲线

```mermaid
xychart-beta
    title "Lincoln-cn/JAiRouter 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-09", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 28, 29, 30, 30]
```

2026-11-24 27 → 2026-12-23 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `94fe33c4ab62` · [字段定义](../../DATASET.md)*
