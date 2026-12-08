# agentjido/req_llm

⭐ 613 · Elixir · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/agentjido/req_llm) · [官网](https://jido.run/ecosystem/req_llm) · 组织维护

**给 Elixir 开发者的跨厂商 LLM API 统一调用库**

基于 Req 与 Finch 构建的 Elixir 库，为不同 LLM API 提供标准化的请求与响应接口。提供 Vercel AI SDK 风格的高层函数（generate_text/stream_text/generate_object 等），支持文本、嵌入、图像生成、语音、转录、重排与 OCR 等操作。接入路径分两类：有专属模块的托管 API 与经由 LLMDB 执行契约的共享目录网关；本地运行时（Ollama/LM Studio/vLLM）有独立模块。通过 mix.exs 依赖或 Igniter 安装，部分 provider 需额外添加可选认证依赖。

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

- 跨 provider 统一的请求/响应标准化接口
- 文本、嵌入、图像、语音、转录、重排、OCR 多类操作元数据
- LLMDB 驱动的模型注册表与共享目录网关接入路径
- 结构化输出生成与生产级流式（Finch 承载 SSE）

## 适用场景

- 在 Elixir 应用中接入多家 LLM API 而无需逐家适配
- 通过统一接口在云端 API 与本地 Ollama/vLLM 之间切换
- 生成结构化 JSON 对象与批量嵌入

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
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-18", "2026-11-22", "2026-11-30", "2026-12-08"]
    y-axis "stars" 603 --> 614
    line [604, 606, 607, 608, 610, 611, 613, 613]
```

2026-11-08 604 → 2026-12-08 613（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a6f257bba3d6` · [字段定义](../../DATASET.md)*
