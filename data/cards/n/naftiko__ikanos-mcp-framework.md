# naftiko/ikanos-mcp-framework

⭐ 39 · Java · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/naftiko/ikanos-mcp-framework) · [官网](https://ikanos.io) · 个人维护

**用 YAML 声明式把已有 API 封装成 MCP 工具供 agent 使用**

Ikanos 是一个声明式 MCP 集成框架：用户以单个 YAML 文件声明一项 capability，包含 consumes（接入 HTTP/gRPC/GraphQL/Smithy/JDBC SQL 及上游 MCP 服务器，支持多种认证）、aggregates（条件、循环、并行、提前退出、可恢复的持久化流程）、exposes（同时以 MCP、REST、Control 协议对外提供，可配 TLS）与 binds（密钥注入）四部分。宣称无需编写或编译代码，提供安装脚本与单 Docker 镜像运行方式，并支持 OpenTelemetry、Prometheus 与 OpenAPI 导入导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单个 YAML 声明 capability，接入 HTTP/gRPC/GraphQL/JDBC SQL 与上游 MCP 服务器
- 流程支持条件、并行轨道、forEach 循环、elicit 输入暂停与基于 PostgreSQL 的持久化执行
- 同一 capability 同时以 MCP（tools/resources/prompts/Agent Skills）、REST、Control 提供
- 支持 OpenAPI 导入导出、多格式转 JSON、GraalVM 内联脚本（JavaScript/Python/Groovy）

## 适用场景

- 为 AI agent 提供治理过的、按任务裁剪的 MCP 工具
- 在遗留或混乱的 API 之上封装统一的契约
- 把同一份领域逻辑同时作为 REST 与 MCP 服务给不同客户端

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Ikanos** is the open source engine that integrates the data and APIs you already own into governed, right-sized ca
> L26: Ikanos is effectively an agentic workflow engine whose flows run as long-lived MCP tasks, survive a restart with du

## 星数曲线

```mermaid
xychart-beta
    title "naftiko/ikanos-mcp-framework 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-12-30 39 → 2027-01-02 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `b62d83626638` · [字段定义](../../DATASET.md)*
