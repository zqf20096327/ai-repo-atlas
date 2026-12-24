# agentjido/req_llm

⭐ 617 · Elixir · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/agentjido/req_llm) · [官网](https://jido.run/ecosystem/req_llm) · 组织维护

**为 Elixir 开发者提供跨 LLM 提供商的统一调用库**

基于 Req 与 Finch 的 Elixir 库，用于调用各家 LLM API，统一不同提供商之间的请求与响应格式。提供 Vercel AI SDK 风格的高层函数（generate_text/3、stream_text/3、generate_object/4 等），支持文本、嵌入、图像生成、语音、转录、重排与 OCR 等操作类型。集成路径分两类：注册的专属 provider 模块，或经共享 catalog 网关的 OpenAI 兼容协议；模型元数据来自 LLMDB。安装通过 mix igniter 或手动添加依赖。两条路径仅描述请求路由，支持质量另由 fixture 证据分层标注。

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

- 统一接口覆盖 40+ 托管 API 提供商与本地运行时
- 文本、嵌入、图像、语音、转录、重排、OCR 等操作元数据
- 专属 provider 模块 + 共享 catalog 网关两条集成路径
- 结构化输出生成与流式响应（Finch 驱动）

## 适用场景

- 在 Elixir 应用中以同一套代码调用不同 LLM 提供商
- 切换或并列使用多个模型而无需改写请求逻辑
- 接入 Ollama/LM Studio/vLLM 等本地推理服务
- 生成结构化 JSON 输出与嵌入向量

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L13: A Req- and Finch-backed package to call LLM APIs that standardizes requests and responses across providers.
> L17: LLM APIs are inconsistent. ReqLLM provides a unified, idiomatic Elixir interface with standardized requests and res
> L21: - **High-level API** – Vercel AI SDK-inspired functions (`generate_text/3`, `stream_text/3`, `generate_object/4` an

## 星数曲线

```mermaid
xychart-beta
    title "agentjido/req_llm 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 610 --> 617
    line [611, 613, 614, 615, 614, 616]
```

2026-11-25 611 → 2026-12-24 616（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e994683de023` · [字段定义](../../DATASET.md)*
