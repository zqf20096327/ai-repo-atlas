# go-taas/go-taas

⭐ 112 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/go-taas/go-taas) · [官网](https://go-taas.com) · 组织维护 · 中文 README

**面向企业的 Kubernetes 上 LLM 部署、计量与计费平台**

构建在 Kubernetes 上的开源 LLM 推理与计费平台：管理员在异构加速卡上按模型与卡型定价部署开源模型，租户通过 OpenAI 兼容 API（/v1/chat/completions）消费，网关层做认证、token 计量与结算。核心机制包括 KServe LLMInferenceService 分布式推理、HAMI vGPU 切片池、控制面/数据面分离（Envoy + Wasm 插件）、两级路由与故障转移、预付/后付账户模式。README 状态为 Enterprise-ready 且处于建设期（微信 SSO 未实现），提供终端用户与管理员两个控制台，支持 Docker Compose 与 Helm 部署。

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

- OpenAI 兼容推理网关，认证/计量/路由在 Wasm 插件中执行
- 模型×卡型价格矩阵，token 计量凭证与异步结算
- HAMI vGPU 切片与 KServe 分布式推理（prefill/decode）
- 路由组智能路由（加权/成本/延迟优先）与外部提供商接入

## 适用场景

- 在企业内部搭建多租户 LLM 推理与计量计费服务
- 按模型与 GPU 卡型统一定价并出具用量账单
- 管理异构加速卡上的模型部署与扩缩容
- 为 API Key 提供租户隔离、配额与模型授权控制

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Token as a Service — an open-source LLM inference and metering/billing platform for AI agents and applications, bu
> L10: **Go TaaS** is an open-source platform for serving and billing large language models on Kubernetes. Administrators 
> L40: |OpenAI-compatible API|`/v1/chat/completions` is the public data-plane endpoint (streaming included) served by an E

## 星数曲线

```mermaid
xychart-beta
    title "go-taas/go-taas 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 101 --> 113
    line [102, 103, 104, 105, 106, 108, 109, 110, 112, 112]
```

2026-11-12 102 → 2026-12-11 112（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ec13ebf2225c` · [字段定义](../../DATASET.md)*
