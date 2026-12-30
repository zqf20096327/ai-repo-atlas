# ENTERPILOT/GoModel

⭐ 1,506 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ENTERPILOT/GoModel) · [官网](https://gomodel.enterpilot.io/?utm_source=github_desc) · 组织维护

**面向 agent 的自托管 AI 网关：统一多厂商 API 接入与管理**

用 Go 编写的自托管 AI 网关，让应用与 SDK 通过同一端点接入多个 LLM 提供商；接受 OpenAI、Anthropic、Gemini 三种兼容请求格式，官方 SDK 无需改动即可使用。网关层提供按用户/团队/密钥的预算与限流、模型访问控制、精确与语义缓存、虚拟模型负载均衡、会话粘滞、故障转移与熔断、护栏、插件、MCP 聚合，以及 Prometheus/OpenTelemetry 可观测性与仪表盘。配置支持 config.yaml、.env 与仪表盘管理；另有含提示压缩、智能路由、OIDC SSO 的商业版 GoModel Pro。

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

- OpenAI/Anthropic/Gemini 三种兼容 API 格式，官方 SDK 直接可用
- 按密钥的预算、限流、缓存、故障转移与模型访问控制
- MCP 网关聚合与 Passthrough API
- Prometheus 指标、OpenTelemetry 追踪与实时请求日志

## 适用场景

- 为团队统一管理各 LLM 提供商的密钥、预算与用量
- 给自建 agent 一个带故障转移和缓存的单一接入端点
- 在网关层执行请求/响应护栏与访问控制
- 通过仪表盘追踪 token 成本与实时请求

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Run coding agents like Claude Code, Codex, and T3 Code - and the agents you build yourself - through one self-host
> L96: - OpenAI-compatible at `/v1`

## 星数曲线

```mermaid
xychart-beta
    title "ENTERPILOT/GoModel 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1319 --> 1523
    line [1336, 1341, 1422, 1439, 1448, 1451, 1452, 1457, 1466, 1469, 1472, 1471, 1472, 1474, 1476, 1480, 1483, 1485, 1488, 1491, 1494, 1496, 1498, 1501, 1506]
```

2026-12-01 1,336 → 2026-12-30 1,506（+170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `150d01abccc0` · [字段定义](../../DATASET.md)*
