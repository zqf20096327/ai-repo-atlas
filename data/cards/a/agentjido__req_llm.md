# agentjido/req_llm

⭐ 617 · Elixir · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/agentjido/req_llm) · [官网](https://jido.run/ecosystem/req_llm) · 组织维护

**Elixir 开发者的统一 LLM API 调用库**

基于 Req 与 Finch 的 Elixir 包，用于调用各家 LLM API，将不同服务商的请求与响应标准化到同一公开接口。高层 API 提供 generate_text/stream_text/generate_object 等函数；模型元数据来自 LLMDB 依赖；接入路径分专用 provider 模块与共享目录网关两类，覆盖托管 API 与本地运行时（Ollama/LM Studio/vLLM）。支持文本、嵌入、图像生成、语音、转录、rerank、OCR 等操作。通过 Hex.pm 安装，支持 Igniter 一键安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口标准化 40+ 托管 API 与 3 个本地运行时的请求/响应
- 文本、嵌入、图像、语音、转录、rerank、OCR 多类操作元数据
- 流式传输由 Finch 直接处理以绕过 Req 的 SSE 限制
- 应用可自定义 Model Router behaviour 决定模型选择

## 适用场景

- 在 Elixir 应用中用同一套代码切换多个 LLM 服务商
- 调用本地 Ollama/LM Studio/vLLM 服务做推理
- 生成结构化 JSON 输出并映射到函数调用端点
- 对文本/JSON/上下文状态发起评测型模型问答

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: A Req- and Finch-backed package to call LLM APIs that standardizes requests and responses across providers.
> L17: LLM APIs are inconsistent. ReqLLM provides a unified, idiomatic Elixir interface with standardized requests and res
> L267:  - High-level Vercel-AI style helpers (`generate_text/3`, `stream_text/3`, `generate_object/4`, bang variants)

## 星数曲线

```mermaid
xychart-beta
    title "agentjido/req_llm 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 610 --> 618
    line [611, 613, 614, 615, 614, 616, 617, 617]
```

2026-11-27 611 → 2026-12-26 617（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a4b555a9c538` · [字段定义](../../DATASET.md)*
