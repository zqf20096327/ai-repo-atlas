# agentjido/req_llm

⭐ 617 · Elixir · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/agentjido/req_llm) · [官网](https://jido.run/ecosystem/req_llm) · 组织维护

**面向 Elixir 开发者的多提供商 LLM 调用统一接口库**

构建在 Req 与 Finch 之上的 Elixir 库，用于调用各家 LLM API，将不同提供商的请求与响应标准化。提供 Vercel AI SDK 风格的高层函数（generate_text、stream_text、generate_object 等），支持文本、嵌入、图像、语音、转录、rerank、OCR 等操作元数据。集成路径分两类：注册的专属 provider 模块，以及经 LLMDB 执行契约的共享目录网关；本地运行时（Ollama、LM Studio、vLLM）有专属模块。模型元数据来自 LLMDB 依赖，含成本、上下文长度、弃用信息。通过 mix/Hex 安装。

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

- 统一接口跨提供商调用 LLM API，基于 Req（请求/响应）与 Finch（流式）
- 两类集成路径：专属 provider 模块与 OpenAI 兼容共享目录网关
- 支持文本、嵌入、图像生成、语音、转录、rerank、OCR 操作
- 提供应用自定义模型路由 behaviour（ReqLLM.Router）

## 适用场景

- 在 Elixir 应用中以同一 API 调用多家 LLM 提供商
- 接入本地 Ollama/LM Studio/vLLM 运行时
- 生成结构化 JSON 输出与嵌入
- 在应用中实现自定义模型路由策略

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: A Req- and Finch-backed package to call LLM APIs that standardizes requests and responses across providers.
> L17: LLM APIs are inconsistent. ReqLLM provides a unified, idiomatic Elixir interface with standardized requests and res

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b7d0e161f78b` · [字段定义](../../DATASET.md)*
