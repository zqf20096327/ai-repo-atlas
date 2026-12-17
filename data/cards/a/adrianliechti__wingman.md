# adrianliechti/wingman

⭐ 81 · Go · MIT · 推送 2026-12-14 · [GitHub](https://github.com/adrianliechti/wingman) · 个人维护

**统一接入多家模型供应商的 LLM 推理网关**

开源推理枢纽，将各模型供应商与本地运行时收拢在单一 OpenAI/Anthropic/Gemini 兼容 API 之后；以 YAML 配置声明供应商、模型、凭据、文档处理管线、工具与 Agent。内置 RAG（文档抽取、分段、检索）、工具与函数调用、MCP 服务端/客户端、路由与负载均衡、按供应商/模型的速率限制、令牌与 OIDC 认证、OpenTelemetry 可观测。以 Go 源码运行（task server 或 go run），优雅关闭支持请求排空。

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

- 单一入口提供 OpenAI/Anthropic/Gemini/Tavily/Exa/MCP 兼容端点
- 支持 Ollama、LLAMA.CPP 本地运行时与 gRPC 自定义插件接入
- 内置 RAG 管线、Agent 链、MCP server/client 与函数调用
- 路由/负载均衡/速率限制/OIDC 认证/OpenTelemetry 集成

## 适用场景

- 统一网关管理多个模型供应商与本地部署
- 搭建企业级 RAG 与知识检索应用
- 为多步推理 Agent 工作流提供工具与函数调用
- 高并发部署下做负载均衡与故障转移

## 场景标签

`RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Wingman is an open-source inference hub that simplifies building and deploying large language model (LLM) applicatio
> L109: Developers can define providers, models, credentials, document processing pipelines, tools, and advanced AI workfl

## 星数曲线

```mermaid
xychart-beta
    title "adrianliechti/wingman 星数(近 2 点)"
    x-axis ["2026-11-18", "2026-12-17"]
    y-axis "stars" 80 --> 82
    line [81, 81]
```

2026-11-18 81 → 2026-12-17 81（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `398750ed088f` · [字段定义](../../DATASET.md)*
