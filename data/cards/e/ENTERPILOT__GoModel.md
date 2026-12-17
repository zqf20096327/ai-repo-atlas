# ENTERPILOT/GoModel

⭐ 1,472 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ENTERPILOT/GoModel) · [官网](https://gomodel.enterpilot.io/?utm_source=github_desc) · 组织维护

**Go 编写的 AI 网关：统一多家 LLM 接入并跟踪成本**

用 Go 实现的 AI 网关/控制平面，以 OpenAI、Anthropic、Gemini 兼容端点统一接入多家模型提供商，官方 SDK 改 base URL 即可使用。提供缓存、成本跟踪、预算与速率限制、虚拟模型负载均衡、会话固定、failover、guardrails、插件、MCP 网关与 Prometheus/OpenTelemetry 可观测性。通过 Docker 或安装脚本部署，带管理 dashboard 与 Playground。商业版 GoModel Pro 另提供提示压缩、智能路由与 OIDC 单点登录。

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

- OpenAI/Anthropic/Gemini 三种兼容 API 格式，官方 SDK 改 base URL 即用
- 缓存、预算、速率限制、成本跟踪与用量分析
- failover、密钥轮换、会话固定与虚拟模型负载均衡
- Prometheus 指标、OpenTelemetry 追踪与 dashboard 内 Playground

## 适用场景

- 为多个 LLM 提供商提供统一 API 入口并跟踪成本
- 按用户/团队设置预算与速率限制
- 在提供商故障时自动切换到备用通道
- 在网关层执行请求/响应策略与缓存

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L17:  GoModel is the fastest and the most resource-efficient AI Gateway (the self-reproducible benchmarks). It's an alte
> L84: - OpenAI-compatible at `/v1`
> L185: - MCP gateway - aggregate your MCP servers behind one authenticated endpoint

## 星数曲线

```mermaid
xychart-beta
    title "ENTERPILOT/GoModel 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1307 --> 1487
    line [1322, 1324, 1323, 1324, 1323, 1322, 1328, 1331, 1333, 1335, 1336, 1341, 1422, 1439, 1448, 1451, 1452, 1457, 1466, 1469, 1472, 1471, 1472]
```

2026-11-18 1,322 → 2026-12-17 1,472（+150）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `b10fe58833d2` · [字段定义](../../DATASET.md)*
