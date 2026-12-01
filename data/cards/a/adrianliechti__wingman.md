# adrianliechti/wingman

⭐ 81 · Go · MIT · 推送 2026-11-25 · [GitHub](https://github.com/adrianliechti/wingman) · 个人维护

**开源 LLM 推理中心：统一 API 前置多家模型供应商**

开源推理中心，将多家模型供应商与本地运行时聚合在单一 OpenAI、Anthropic、Gemini 兼容 API 之后，通过 YAML 配置接入 RAG 文档处理、Agent 链、工具与 function calling、MCP 服务器/客户端、路由与负载均衡、限流、认证及 OpenTelemetry 监控。支持文本、嵌入、图像生成、语音转写、语音合成等多类模型端点，可经 `task server` 或 `go run .` 启动，客户端按 OpenAI 兼容方式调用。README 未给出 Docker 部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一入口兼容 OpenAI、Anthropic、Gemini API 格式
- MCP 服务器与客户端双向实现，支持 HTTP streaming 与 SSE
- YAML 配置定义 providers、工具、Agent 与流水线
- 路由、负载均衡、限流与 OpenTelemetry 可观测性

## 适用场景

- 统一接入多家 LLM 供应商并按配置路由与限流
- 通过文档提取与检索能力构建 RAG 应用
- 在企业内部署带负载均衡与故障回退的 LLM 服务
- 为 Agent 应用聚合工具调用与 MCP 服务器

## 场景标签

`RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Wingman is an open-source inference hub that simplifies building and deploying large language model (LLM) applicatio
> L109: Developers can define providers, models, credentials, document processing pipelines, tools, and advanced AI workfl
> L168: task server        # or: go run .

## 星数曲线

```mermaid
xychart-beta
    title "adrianliechti/wingman 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 78 --> 82
    line [79, 80, 79, 81, 81]
```

2026-10-29 79 → 2026-12-01 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `842a00afeced` · [字段定义](../../DATASET.md)*
