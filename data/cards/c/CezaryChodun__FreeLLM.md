# CezaryChodun/FreeLLM

⭐ 35 · Go · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/CezaryChodun/FreeLLM) · 个人维护

**在多家 LLM 免费额度间自动路由请求的 LiteLLM 代理**

基于 LiteLLM 的开源代理层：聚合多家 LLM 供应商（Gemini、Groq）的免费额度，实时追踪 token/请求数配额，将请求路由到剩余额度最多的模型，以 OpenAI 兼容端点对外提供服务，任何 OpenAI 兼容客户端可直接接入。Docker Compose 部署四个容器（代理、LiteLLM、PostgreSQL 用量库、Prometheus 指标）。支持按命名的模型组路由。README 提示若密钥挂在付费计划下可能产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 追踪 TPM/RPM/RPD 三类配额，按最保守利用率选择模型
- 暴露 OpenAI 兼容端点，兼容客户端直接连接
- 模型组（model groups）机制按子集路由请求
- Docker Compose 一键部署含 PostgreSQL 用量库与 Prometheus 指标

## 适用场景

- 用多家免费 API 额度拼接出可用的 LLM 服务
- 给 OpenAI 兼容的编码 agent 提供统一接入端点
- 避免单个免费模型触发限流

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: FreeLLM is an open-source proxy that lets you use large language models **completely free** by leveraging the free 
> L18: - **OpenAI-compatible API** – FreeLLM exposes standard OpenAI-compatible endpoints. Any tool, library, or agent tha
> L88: - **litellm** – LLM gateway (port 4000)

## 星数曲线

```mermaid
xychart-beta
    title "CezaryChodun/FreeLLM 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-12-30 35 → 2027-01-02 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `432bb3aa8d0c` · [字段定义](../../DATASET.md)*
