# agentjido/req_llm

⭐ 617 · Elixir · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/agentjido/req_llm) · [官网](https://jido.run/ecosystem/req_llm) · 组织维护

**给 Elixir 开发者统一调用多家 LLM API 的库**

基于 Req 与 Finch 构建的 Elixir 包，统一各提供商的 LLM API 请求与响应格式。内置模型元数据目录（来自 LLMDB），支持文本生成、流式、嵌入、图像、语音、转写、重排、OCR 等操作；提供商接入分专属模块与共享目录网关两条路径。安装走 Hex 依赖（mix.exs 添加 {:req_llm, "~> 1.29"}），两个提供商的可选认证依赖需自行添加；README 记录了 1.9.0–1.28.0 的 TLS 证书验证安全公告并要求升级至 1.29.0。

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

- 统一接口覆盖 40+ 托管 API 提供商与 Ollama/LM Studio/vLLM 本地运行时
- 支持 text/embedding/image/speech/transcription/rerank/OCR 等多种操作类型
- 专用提供商模块与共享 OpenAI 兼容目录网关两条接入路径
- 结构化输出生成（generate_object/4、Output 描述符）与模型路由 behaviour

## 适用场景

- 在 Elixir 应用中用统一 API 调用多家 LLM 提供商
- 通过 Ollama/vLLM 等本地运行时调用自托管模型
- 为应用实现自定义模型路由策略

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: A Req- and Finch-backed package to call LLM APIs that standardizes requests and responses across providers.
> L17: LLM APIs are inconsistent. ReqLLM provides a unified, idiomatic Elixir interface with standardized requests and res
> L257: - **Provider-agnostic model registry**

## 星数曲线

```mermaid
xychart-beta
    title "agentjido/req_llm 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 612 --> 619
    line [613, 614, 615, 614, 616, 617, 618, 617]
```

2026-12-01 613 → 2026-12-30 617（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c59cf527cfb6` · [字段定义](../../DATASET.md)*
