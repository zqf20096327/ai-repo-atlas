# Oaklight/llm-rosetta

⭐ 107 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Oaklight/llm-rosetta) · [官网](https://llm-rosetta.readthedocs.io) · 个人维护

**面向开发者的 LLM API 格式互转库与自托管网关**

提供 Python 库与自托管网关两种形态，通过中心中间表示（IR）在 OpenAI、Anthropic、Google 等多种 API 格式间做双向转换，覆盖请求、响应、流式分块、工具调用与推理块。库形态不引入 provider SDK、运行时不依赖第三方包；网关提供加权轮询路由、密钥轮换、故障转移、限流、日志指标与管理控制台。格式差异以声明式 provider shim 描述。发布渠道含 PyPI、Docker Hub 与 GitHub standalone 二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意支持格式经 hub-and-spoke IR 双向转换，含流式分块
- 库与网关运行同一套转换器，库内转换无需网络请求
- 网关内置加权轮询/亲和路由、密钥轮换、failover 与管理控制台
- 核心零第三方运行时依赖（Python 3.11+）

## 适用场景

- 让只支持 OpenAI 格式的客户端调用 Anthropic/Google 模型
- 自托管统一接入多家上游并集中管理密钥与路由
- 在应用内以 IR 形式保存会话历史，切换 provider 不改代码
- 校验自建端点是否符合各官方 API 格式（配合 llm-comply）

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Making AI APIs interoperable.** LLM-Rosetta is an open-source Python library
> L27: - **Self-hosted gateway** — connect coding agents, SDKs and other HTTP clients
> L110: - **Gateway** — an HTTP proxy with weighted round-robin and affinity routing,

## 星数曲线

```mermaid
xychart-beta
    title "Oaklight/llm-rosetta 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-25"]
    y-axis "stars" 99 --> 108
    line [102, 101, 102, 100, 101, 102, 105, 106, 107, 107]
```

2026-11-26 102 → 2026-12-25 107（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `dbb009108cbe` · [字段定义](../../DATASET.md)*
