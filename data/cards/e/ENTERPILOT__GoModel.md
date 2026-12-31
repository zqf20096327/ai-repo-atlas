# ENTERPILOT/GoModel

⭐ 1,506 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ENTERPILOT/GoModel) · [官网](https://gomodel.enterpilot.io/?utm_source=github_desc) · 组织维护

**面向 agent 的自托管 AI 网关：统一多提供商 API 接入**

用 Go 编写的自托管 AI 网关，让 Claude Code、Codex 等编码 agent 及自建 agent 通过同一端点访问多家 LLM 提供商。提供 OpenAI、Anthropic、Gemini 三种兼容 API 格式，官方 SDK 无需改动即可使用。核心机制包括按用户/团队/key 的预算与限流、缓存、故障转移、虚拟模型负载均衡、会话粘滞、护栏与插件系统、Prometheus/OpenTelemetry 可观测性。配置支持 .env、config.yaml 与仪表盘；另有含智能路由、OIDC SSO 的商业版 Pro。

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

- OpenAI/Anthropic/Gemini 三种兼容 API 端点，官方 SDK 直接可用
- 预算、限流、成本追踪、缓存、故障转移、会话粘滞等网关功能
- MCP 网关与 Passthrough API、护栏与插件机制
- Prometheus 指标、OpenTelemetry 追踪与实时请求流

## 适用场景

- 给编码 agent（Claude Code/Codex 等）统一配置模型端点与密钥
- 企业为每个开发者和 agent 分配预算、限流与模型访问权限
- 多提供商间做故障转移与虚拟模型负载均衡
- 在仪表盘中追踪 token 用量与成本

## 场景标签

`模型网关` `编码 Agent` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Run coding agents like Claude Code, Codex, and T3 Code - and the agents you build yourself - through one self-host
> L96: - OpenAI-compatible at `/v1`
> L216: GoModel Pro is the commercial build: the same gateway, configuration, and dashboard, with licensed extensions.

## 星数曲线

```mermaid
xychart-beta
    title "ENTERPILOT/GoModel 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1325 --> 1522
    line [1341, 1422, 1439, 1448, 1451, 1452, 1457, 1466, 1469, 1472, 1471, 1472, 1474, 1476, 1480, 1483, 1485, 1488, 1491, 1494, 1496, 1498, 1501, 1506, 1506]
```

2026-12-02 1,341 → 2026-12-31 1,506（+165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `628d3c92077f` · [字段定义](../../DATASET.md)*
