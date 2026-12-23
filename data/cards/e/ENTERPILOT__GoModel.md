# ENTERPILOT/GoModel

⭐ 1,488 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ENTERPILOT/GoModel) · [官网](https://gomodel.enterpilot.io/?utm_source=github_desc) · 组织维护

**面向 agent 的自托管 AI 网关：统一多家 LLM API 并集中管控用量**

用 Go 编写的自托管 AI 网关，运行 Coding agent（如 Claude Code、Codex）与自建 agent 的请求。提供 OpenAI、Anthropic、Gemini 三种兼容端点，官方 SDK 无需改动即可接入；支持 40 余家 LLM 提供商及任意 OpenAI 兼容后端。核心机制包括按用户/key 的预算与速率限制、精确与语义缓存、虚拟模型负载均衡、会话粘滞、故障转移与熔断、MCP 聚合、Prometheus/OpenTelemetry 可观测性。配置走 config.yaml/.env/环境变量，仪表盘可管理设置。商业版 Pro 另含提示压缩、智能路由与 OIDC SSO。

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

- OpenAI/Anthropic/Gemini 三种兼容 API 端点，官方 SDK 无改动接入
- 40 余家提供商支持及 OpenAI 兼容后端通用接入
- 预算、速率限制、模型访问控制按用户路径分层管理
- Prometheus 指标、OpenTelemetry 追踪与实时请求流

## 适用场景

- 为团队的多个 agent 统一分配 key、预算与模型权限
- 通过缓存与故障转移降低 LLM 调用成本并保持可用性
- 集中追踪各 agent 的 token 用量与花费明细
- 把多个 MCP 服务器聚合到一个带鉴权的端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  GoModel - The AI gateway for agents
> L17:  Run coding agents like Claude Code, Codex, and T3 Code - and the agents you build yourself - through one self-host
> L29: This year, enterprises use AI through agents more than through plain SDK calls - and that traffic is where the spen

## 星数曲线

```mermaid
xychart-beta
    title "ENTERPILOT/GoModel 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1306 --> 1504
    line [1322, 1328, 1331, 1333, 1335, 1336, 1341, 1422, 1439, 1448, 1451, 1452, 1457, 1466, 1469, 1472, 1471, 1472, 1474, 1476, 1480, 1483, 1485, 1488]
```

2026-11-24 1,322 → 2026-12-23 1,488（+166）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `3a7ad687fa16` · [字段定义](../../DATASET.md)*
