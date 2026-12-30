# ENTERPILOT/GoModel

⭐ 1,506 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ENTERPILOT/GoModel) · [官网](https://gomodel.enterpilot.io/?utm_source=github_desc) · 组织维护

**自托管 AI 网关：为 agent 统一多家模型 API 接入与管理**

用 Go 编写的自托管 AI 网关：应用与 SDK 通过 OpenAI、Anthropic、Gemini 三种兼容端点访问多家 LLM 提供商，官方 SDK 无需改动只需改 base URL。提供按用户/密钥的预算、速率限制、模型访问控制、缓存、故障转移、会话保持、成本追踪，以及 Prometheus/OpenTelemetry 可观测性和仪表盘。含 MCP 网关聚合与插件机制；另有商业版 GoModel Pro 提供提示压缩、智能路由与 OIDC 单点登录。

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

- 三种兼容 API 格式（OpenAI/Anthropic/Gemini），官方 SDK 无需改动即可接入
- 按密钥的预算、速率限制、模型访问控制与成本追踪
- 故障转移、重试、断路器与会话保持路由
- Prometheus 指标、OpenTelemetry 追踪与实时请求日志

## 适用场景

- 为团队 agent 统一分配密钥、预算与模型权限
- 多提供商间做故障转移与负载均衡
- 追踪并分析各 agent 的 token 用量与成本
- 把多个 MCP 服务器聚合到一个认证端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Run coding agents like Claude Code, Codex, and T3 Code - and the agents you build yourself - through one self-host
> L29: This year, enterprises use AI through agents more than through plain SDK calls - and that traffic is where the spen
> L94: GoModel accepts requests in three compatible formats:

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7365b9ecefbe` · [字段定义](../../DATASET.md)*
