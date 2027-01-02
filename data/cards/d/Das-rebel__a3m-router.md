# Das-rebel/a3m-router

⭐ 19 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Das-rebel/a3m-router) · [官网](https://das-rebel.github.io/a3m-router/) · 个人维护

**自托管 LLM 网关：为开发者在多个模型提供方间路由请求**

以 OpenAI 兼容代理形式运行的多模型路由网关：请求指向 localhost:8787/v1 后，按启发式规则选择提供方层级，带健康感知故障转移、瞬态错误重试、Prometheus 指标、成本计数与 API key 鉴权；配置 83 个提供方（其中 Anthropic/Google/Ollama 有专属请求路径），并记录隐私安全的执行记忆用于评估。路由选择仍为启发式，记忆驱动路由仅影子记录。通过 npm/pip/Docker 分发，提供 Python SDK、CLI 与 MCP server 入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容代理，model="auto" 即可接入，83 个提供方配置
- 健康感知故障转移与瞬态错误有界重试，响应报告实际服务方
- Prometheus 指标、成本计数与非回环绑定强制鉴权
- 提供 Python SDK、MCP server 与 eval 评测工具链

## 适用场景

- 在多个模型提供方之间做成本感知路由与自动故障转移
- 用 OpenAI SDK 不改代码接入自托管网关
- 通过 /metrics 与成本摘要监控请求开销
- 把网关作为 MCP 工具暴露给 agent 使用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > A self-hosted, OpenAI-compatible gateway building toward the **evidence layer for multi-model AI operations**. A3M
> L24: - **OpenAI-compatible proxy** — point any OpenAI SDK at `http://localhost:8787/v1`, send
> L41: - **Prometheus metrics** — `GET /metrics` exposes request counts, latency and cost counters.

## 星数曲线

```mermaid
xychart-beta
    title "Das-rebel/a3m-router 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-23", "2027-01-02"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-04 18 → 2027-01-02 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7cc1f6b72376` · [字段定义](../../DATASET.md)*
