# adrianliechti/wingman

⭐ 81 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/adrianliechti/wingman) · 个人维护

**面向开发者的大模型推理网关：统一 API 接入多厂商**

开源推理枢纽，把 OpenAI、Anthropic、Gemini、AWS Bedrock、Ollama、LLAMA.CPP 等厂商与本地运行时置于一个兼容 OpenAI/Anthropic/Gemini 的 API 之后，通过 YAML 配置即可启用 RAG、Agent、工具调用、MCP、路由、限流与 OpenTelemetry。提供轮询负载均衡、模型回退、每提供者/模型限流、静态令牌与 OIDC 认证。以 Go 实现，`task server` 或 `go run .` 启动；采样参数（temperature 等）不可配置。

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

- 单一入口兼容 OpenAI/Anthropic/Gemini/Tavily/Exa/MCP 多种 API 家族
- 通过 gRPC 插件接入自定义模型、嵌入器、抽取器与工具
- 内置 RAG 文档抽取/分段/检索管线与 Agent 工具链
- 路由、负载均衡、限流与 OpenTelemetry 可观测性由配置驱动

## 适用场景

- 企业内用一个统一 API 聚合多家模型服务
- 搭建文档问答的 RAG 管线
- 高并发部署中的负载均衡与故障回退
- 让现有 OpenAI/Anthropic 客户端直接复用后端任意模型

## 场景标签

`模型网关` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: Wingman is an open-source inference hub that simplifies building and deploying large language model (LLM) applicatio
> L109: Developers can define providers, models, credentials, document processing pipelines, tools, and advanced AI workfl
> L109: Developers can define providers, models, credentials, document processing pipelines, tools, and advanced AI workfl

## 星数曲线

```mermaid
xychart-beta
    title "adrianliechti/wingman 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 80 --> 82
    line [81, 81]
```

2026-11-23 81 → 2026-12-22 81（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f4e7d2344f40` · [字段定义](../../DATASET.md)*
