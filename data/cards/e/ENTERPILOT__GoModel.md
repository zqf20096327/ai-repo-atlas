# ENTERPILOT/GoModel

⭐ 1,457 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/ENTERPILOT/GoModel) · [官网](https://gomodel.enterpilot.io/?utm_source=github_desc) · 组织维护

**面向开发者的 Go 编写 AI 网关：统一 API 接入多家模型提供商**

用 Go 编写的 AI 网关/控制平面/代理，提供 OpenAI、Anthropic、Gemini 三种兼容 API 格式，官方 SDK 无需改动即可使用。功能覆盖响应缓存、成本跟踪、预算与速率限制、虚拟模型与负载均衡、会话保持、故障转移、护栏、MCP 网关、可观测性（Prometheus/OpenTelemetry）等。通过 Docker、安装脚本或 Docker Compose 部署，提供 Web 管理面板。商业版 GoModel Pro 增加提示压缩、智能路由、OIDC 单点登录扩展。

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

- OpenAI/Anthropic/Gemini 三种兼容 API，官方 SDK 不改动即可接入
- 缓存、预算、速率限制、成本跟踪与用量分析
- 故障转移、会话保持与虚拟模型负载均衡
- Prometheus 指标、OpenTelemetry 追踪与仪表盘实时请求流

## 适用场景

- 为多个模型提供商做统一 API 接入与密钥管理
- 追踪和限制团队/用户的 LLM 支出与用量
- 为上游模型服务配置故障转移与负载均衡
- 在网关层实施请求/响应护栏策略

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L84: - OpenAI-compatible at `/v1`
> L94: ## List of Supported LLM Providers
> L168: - Caching - exact and semantic response caching, so repeated prompts cost nothing

## 星数曲线

```mermaid
xychart-beta
    title "ENTERPILOT/GoModel 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1296 --> 1466
    line [1310, 1315, 1318, 1317, 1320, 1321, 1322, 1324, 1323, 1324, 1323, 1322, 1328, 1331, 1333, 1335, 1336, 1341, 1422, 1439, 1448, 1451, 1452, 1452]
```

2026-11-08 1,310 → 2026-12-08 1,452（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `ce2acb9b2ecf` · [字段定义](../../DATASET.md)*
