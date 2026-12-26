# go-taas/go-taas

⭐ 100 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/go-taas/go-taas) · [官网](https://go-taas.com) · 组织维护 · 中文 README

**Kubernetes 上的开源 LLM 推理与计量计费平台**

面向在 Kubernetes 上运营 LLM 服务的平台：管理员将开源模型部署到异构加速卡，按模型×卡类型定价；Agent 与 SDK 通过 OpenAI 兼容 API（/v1/chat/completions）消费模型，网关侧 Wasm 插件完成认证、令牌计量与路由，计量凭证异步结算。控制面/数据面分离为两个独立 Envoy 网关，推理服务以 KServe LLMInferenceService 运行，HAMi 仅用于 GPU 切片。组件包括 taas-server（20+ 微服务单 Deployment）、taas-controller（RabbitMQ 驱动调谐）、PostgreSQL/Redis。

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

- OpenAI 兼容推理网关：认证、计量、路由在数据面 Wasm 插件中完成
- 模型×卡类型价格矩阵、令牌计量凭证、预付费/后付费结算与发票
- 路由组支持加权/成本/延迟优先策略与关键词意图规则
- vGPU 切片池、扩缩容至零、批推理与成本优化建议引擎

## 适用场景

- 在企业 Kubernetes 集群上向内部团队或租户提供按量计费的 LLM API
- 统一管理多厂商加速卡上的模型部署与推理服务
- 为 AI Agent 平台提供多租户 API Key 隔离、配额与用量分析
- 通过提示词库与 Playground 做模型对比与提示词评测

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Token as a Service — an open-source LLM inference and metering/billing platform for AI agents and applications, bu
> L10: **Go TaaS** is an open-source platform for serving and billing large language models on Kubernetes. Administrators 
> L95: - Inference traffic flows **Envoy data plane → Wasm plugin (auth · rate limits · metering · routing) → model-router

## 星数曲线

```mermaid
xychart-beta
    title "go-taas/go-taas 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 99 --> 113
    line [106, 108, 109, 110, 112, 106, 100, 101, 100, 100]
```

2026-11-27 106 → 2026-12-26 100（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `45e49284894f` · [字段定义](../../DATASET.md)*
