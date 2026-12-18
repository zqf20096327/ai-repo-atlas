# go-taas/go-taas

⭐ 106 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/go-taas/go-taas) · [官网](https://go-taas.com) · 组织维护

**面向运营者的 Kubernetes 上 LLM 部署、计量与计费平台**

Go TaaS 是一个部署在 Kubernetes 上的开源 LLM 推理与计量计费平台。管理员将开源模型（Qwen、DeepSeek、LLaMA 等）部署到多种异构加速卡上，按模型×卡型定价；Agent 与 SDK 通过 OpenAI 兼容 API 消费模型，平台在网关侧按 API Key 做隔离、token 计量与结算。推理服务以 KServe LLMInferenceService 运行，控制面与数据面网关分离，计量与路由由 Wasm 插件承担；附带用户/管理双控制台、批推理、压测与成本优化建议。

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

- OpenAI 兼容 /v1/chat/completions 网关，认证、计量、路由在 Wasm 插件内执行
- 按模型×卡型的价格矩阵，token 计量以防篡改凭证记录并按 API Key 异步结算
- 基于 HAMI 的 vGPU 切片池，多小推理任务共调度到单卡（binpack/spread）
- 路由组提供加权/成本优先/延迟优先策略与关键词意图规则

## 适用场景

- 在企业内部搭建统一的 LLM 网关并按租户计量计费
- 将多个异构 GPU 集群上的模型统一注册、定价与发布
- 对推理服务做批量异步推理与吞吐/延迟压测

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Go TaaS** is an open-source platform for serving and billing large language models on Kubernetes. Administrators 
> L98: - The **gRPC Server's single Deployment hosts all 26 microservices** — `auth`, `tenancy`, `account`, `model`, `imag

## 星数曲线

```mermaid
xychart-beta
    title "go-taas/go-taas 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 102 --> 113
    line [103, 104, 105, 106, 108, 109, 110, 112, 106, 106]
```

2026-11-19 103 → 2026-12-18 106（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cb12008afc85` · [字段定义](../../DATASET.md)*
