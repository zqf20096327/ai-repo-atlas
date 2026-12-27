# Das-rebel/a3m-router

⭐ 19 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Das-rebel/a3m-router) · [官网](https://das-rebel.github.io/a3m-router/) · 个人维护

**自托管 LLM 路由网关：按请求把调用分发到合适提供商**

OpenAI 兼容代理网关，将 `model="auto"` 的请求经启发式分析路由到已配置的提供商，提供健康感知故障转移、瞬时错误有界重试、请求体大小与 schema 校验、成本核算及 Prometheus 指标。配置 83 个提供商，其中 Anthropic、Google、Ollama 有专属请求路径。非本地部署默认强制 Bearer 认证。通过 npm 安装运行，另提供 Docker 镜像、Python SDK 与 MCP server 入口；README 附带可复现的基准评测产物。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容代理，现有 OpenAI SDK 代码无需改动即可接入
- 83 个配置提供商，含故障转移链与有界重试
- GET /metrics 暴露请求量、延迟与成本计数器
- 基准数字附提交在仓库内的可复现评测产物

## 适用场景

- 在多个 LLM 提供商之间按请求自动路由以控制成本
- 为已有 OpenAI SDK 应用添加故障转移与请求校验
- 本地或私有环境自托管 LLM 网关
- 通过 Prometheus 监控网关请求量、延迟与成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # A3M Router — Self-Hosted LLM Routing Gateway
> L3: > An OpenAI-compatible proxy that routes each request to a configured provider that fits the
> L31: - **Provider catalogue** — 83 providers are configured in

## 星数曲线

```mermaid
xychart-beta
    title "Das-rebel/a3m-router 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-23", "2026-12-27"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-28 18 → 2026-12-27 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `45092cbf7622` · [字段定义](../../DATASET.md)*
