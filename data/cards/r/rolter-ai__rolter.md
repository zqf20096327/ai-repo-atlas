# rolter-ai/rolter

⭐ 15 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/rolter-ai/rolter) · [官网](https://rolter-ai.github.io/rolter/) · 组织维护

**Rust 实现的 OpenAI/Anthropic 兼容 AI 网关与负载均衡器**

用 Rust 编写的 AI 网关与负载均衡器：代理商业模型服务商并管理自托管的 OpenAI 兼容推理集群，支持 KV 缓存感知路由、虚拟密钥、预算与速率限制、RBAC、成本/用量追踪，以及无需重启的配置变更。架构分数据平面（rolter-gateway）与 Postgres 支撑的控制平面（rolter-control），附带 Vite+React 仪表盘。当前处于活跃开发状态（WIP），库 crate 无稳定 Rust API，兼容性承诺仅覆盖 HTTP 接口。提供 Docker 单镜像与 docker compose 全栈两种启动方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI/Anthropic API 兼容，客户端可直接接入
- 缓存感知负载均衡：优先路由至 KV 缓存热副本（如 20-30 个 vLLM 实例）
- 虚拟密钥、预算、速率限制、RBAC、成本/用量追踪与免重启配置
- 内置 fake-llm 模型可本地启动首个请求，无需服务商密钥

## 适用场景

- 为团队统一网关接入商业与自托管模型服务
- 对多个 vLLM 实例做缓存感知负载均衡
- 需要密钥管理、配额与成本核算的自托管 LLM 部署
- 离线/内网镜像环境部署 AI 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A high-performance, open-source LiteLLM-proxy alternative in Rust —
> L19: rolter proxies commercial providers and load-balances self-hosted OpenAI-compatible fleets (e.g. 20–30 vLLM instanc
> L27: - **Drop-in** — speak the OpenAI and Anthropic APIs your clients already use.

## 星数曲线

```mermaid
xychart-beta
    title "rolter-ai/rolter 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-30"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-12-01 12 → 2026-12-30 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `869db8f4beb0` · [字段定义](../../DATASET.md)*
