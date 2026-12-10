# boelabs/ai-gateway

⭐ 3 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/boelabs/ai-gateway) · [官网](https://boelabs.com/ai-gateway) · 组织维护

**给产品团队的多供应商 AI 网关：统一 API、路由与密钥管理**

Boelabs 构建的开源 AI 网关，作为部署在模型供应商之前的统一推理层：对外提供 OpenAI 兼容与 Anthropic 兼容等公共 API，内部完成请求到规范表示的转换、加权部署池路由、冷却重试与回退链；同时承担虚拟密钥、速率限制、预算、响应缓存、成本核算与 OpenTelemetry 可观测性。需要 Bun 1.4+、Postgres 18+、Redis 8+ 运行，提供 Docker 镜像与 Compose 文件部署，含可选操作员仪表盘。为 Pre-1.0，契约仍可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一 OpenAI 兼容契约覆盖 Chat Completions、Embeddings、Images、Audio Transcriptions 等
- 加权部署池路由，带冷却、重试与显式回退链
- 虚拟密钥支持模型范围、RPM/TPM 限制与预算
- 可选操作员仪表盘，含配置变更审计与 playground

## 适用场景

- 让多个服务共享一个接入契约，避免每家供应商各配一套 SDK 与密钥
- 供应商故障时通过配置化的回退链切换而不改代码
- 为客户端分发带用量与预算限制的虚拟密钥
- 对 LLM 调用做成本核算与日志追踪

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: A backend-only, provider-agnostic artificial intelligence gateway — built and operated by Boelabs.
> L12: Boelabs AI Gateway gives a product team a single, stable, OpenAI-shaped API in front of every model vendor it
> L13: uses. Applications keep one integration; the gateway owns authentication, routing, rate limiting,

## 星数曲线

```mermaid
xychart-beta
    title "boelabs/ai-gateway 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1fcdd9e89e9a` · [字段定义](../../DATASET.md)*
