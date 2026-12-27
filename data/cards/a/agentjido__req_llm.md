# agentjido/req_llm

⭐ 617 · Elixir · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/agentjido/req_llm) · [官网](https://jido.run/ecosystem/req_llm) · 组织维护

**Elixir 开发者的统一 LLM 调用库：标准化多提供商请求与响应**

基于 Req 与 Finch 的 Elixir 包，用于调用 LLM API，在多家提供商之间统一请求与响应格式。提供受 Vercel AI SDK 启发的高层函数（generate_text/stream_text/generate_object 等），支持文本、嵌入、图像生成、语音、转录、rerank、OCR 与视频等操作。集成路径分两类：带专用模块的提供商，以及经共享目录网关走 OpenAI 兼容协议的提供商；模型元数据来自 LLMDB。通过 mix.exs 依赖或 Igniter 安装。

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

- 统一高层 API：generate_text/3、stream_text/3、generate_object/4 等
- 支持 40+ 托管提供商及 Ollama/LM Studio/vLLM 本地运行时
- 覆盖文本、嵌入、图像、语音、转录、rerank、OCR、视频操作
- 模型元数据（成本、上下文长度、模态、弃用信息）由 LLMDB 提供

## 适用场景

- 在 Elixir 应用中以同一接口接入多家 LLM 提供商
- 对接本地 Ollama/vLLM 服务进行文本生成
- 生成结构化 JSON 输出与多模态内容
- 按应用自定义规则实现模型路由

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: A Req- and Finch-backed package to call LLM APIs that standardizes requests and responses across providers.
> L17: LLM APIs are inconsistent. ReqLLM provides a unified, idiomatic Elixir interface with standardized requests and res
> L21: - **High-level API** – Vercel AI SDK-inspired functions (`generate_text/3`, `stream_text/3`, `generate_object/4` an

## 星数曲线

```mermaid
xychart-beta
    title "agentjido/req_llm 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 610 --> 618
    line [611, 613, 614, 615, 614, 616, 617, 617]
```

2026-11-28 611 → 2026-12-27 617（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2c8c772cbbfe` · [字段定义](../../DATASET.md)*
