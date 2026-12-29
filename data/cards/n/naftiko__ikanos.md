# naftiko/ikanos

⭐ 39 · Java · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/naftiko/ikanos) · [官网](https://ikanos.io) · 组织维护

**给 AI Agent 提供治理化能力引擎：用 YAML 声明并运行集成**

Ikanos 是一个面向 AI Agent 的集成引擎：用户以 YAML 声明"能力"（capability），每个能力对应一个 Agent 任务，包含 consumes（消费现有 HTTP/gRPC/GraphQL/Smithy/JDBC SQL/MCP 上游）、aggregates（流程编排：步骤、条件、循环、并行、提前退出、暂停询问、持久执行）、exposes（同时以 MCP 与 REST 等协议对外服务）和 binds（密钥注入）。支持多种数据格式转 JSON、OpenAPI 导入导出、GraalVM 内联脚本、可观测性与单 Docker 镜像部署。README 未提供完整安装命令细节，仅指向安装文档（安装脚本或 Docker）。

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

- YAML 声明式能力定义：consumes/aggregates/exposes/binds 四部分
- 流程编排支持条件、forEach 循环、并行轨道、elicit 暂停询问与基于 PostgreSQL 的持久执行
- 同一能力同时以 MCP（tools/resources/prompts 等）与 REST 协议服务
- 支持 HTTP/gRPC/GraphQL/Smithy/JDBC SQL/上游 MCP 上游接入，多格式转 JSON

## 适用场景

- 为每个 Agent 任务暴露恰好所需的工具与上下文
- 为遗留或零散 API 加一层干净的治理契约供 Agent 调用
- 一份领域定义同时服务 REST 与 MCP 客户端

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Ikanos** is the open source engine that integrates the data and APIs you already own into governed, right-sized ca
> L26: Ikanos is effectively an agentic workflow engine whose flows run as long-lived MCP tasks, survive a restart with du
> L43: - :robot: **You're building AI agents** — give agents governed MCP tools and Agent Skills without writing handlers,

## 星数曲线

```mermaid
xychart-beta
    title "naftiko/ikanos 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-27", "2026-12-29"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-30 38 → 2026-12-29 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5c7bf1c94987` · [字段定义](../../DATASET.md)*
