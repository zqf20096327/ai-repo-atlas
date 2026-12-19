# labstack/pitot

⭐ 201 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/labstack/pitot) · [官网](https://pitot.dev) · 组织维护

**单二进制可观测性平台：摄取 OTLP，存 Parquet，用 DuckDB 查询**

单二进制可观测性平台，将 OpenTelemetry 的 traces、logs、metrics 经 OTLP gRPC/HTTP 摄取到本地 Parquet 存储，用 DuckDB 做分析，提供 Explore 与 PitotQL 查询、仪表盘与告警。附带调查 agent（以自然语言回答遥测问题，需配置 Anthropic/OpenAI 密钥）与 MCP 服务器供外部 agent 接入。无 AI 提供商时聊天禁用，其余功能照常。单节点架构，无集群与复制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OTLP 摄取 + 本地 Parquet 存储 + DuckDB 分析，单进程单数据目录
- 内置调查 agent 支持自然语言问答，亦可经 MCP 接入外部 agent
- 无需 AI 提供商即可用 Explore/PitotQL 查询遥测
- 架构部分含异常检测与 webhook 告警

## 适用场景

- 在单台机器上自托管采集并查询服务 traces/logs/metrics
- 排查线上事故时用自然语言提问遥测数据
- 通过 MCP 让自己的 agent 查询团队遥测

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: **Observability your agents can operate.** Send OpenTelemetry to one binary, then investigate with
> L26: - OTLP ingest over gRPC and HTTP, with local Parquet storage and DuckDB analytics.
> L28: - An investigation agent that answers questions about your telemetry in plain language.

## 星数曲线

```mermaid
xychart-beta
    title "labstack/pitot 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 141 --> 206
    line [146, 152, 155, 158, 160, 162, 163, 164, 165, 166, 168, 170, 171, 173, 175, 184, 198, 201, 201]
```

2026-11-20 146 → 2026-12-19 201（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3c9344bbdd03` · [字段定义](../../DATASET.md)*
