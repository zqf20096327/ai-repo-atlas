# uwuclxdy/ollama-lmstudio-proxy

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/uwuclxdy/ollama-lmstudio-proxy) · 个人维护

**让 Ollama API 客户端直接使用 LM Studio 模型的 Rust 代理服务器**

用 Rust 编写的协议转换代理：在本地监听 Ollama 默认端口 11434，把 Ollama API 请求翻译并转发给运行在 1234 端口的 LM Studio。覆盖 chat、generate、embeddings、tags 等全部 Ollama 端点，支持 SSE 流式与取消、模型名映射与别名、`think`/`reasoning_effort` 推理参数、按请求 `num_ctx` 上下文窗口（模型随之重载），以及 `/v1/*` 与 Anthropic Messages、OpenAI Responses 的透传。提供 Bearer 鉴权选项；运行前需停掉本机 Ollama 以释放端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖全部 Ollama 端点，含 embeddings、pull、create、blobs 等管理端点
- 支持 SSE 流式输出与请求取消，`think` 与 `reasoning_effort` 参数
- /v1/* 透传至 LM Studio，含 Anthropic Messages 与 OpenAI Responses 协议
- 无需 ollama.com 账号提供 /api/web_fetch 与 /api/web_search 工具端点

## 适用场景

- 让 Claude Code 连接 LM Studio 加载的本地模型
- 把 VSCode Copilot 或 Open WebUI 的 Ollama 后端指向 LM Studio
- 在只有 OpenAI 兼容客户端之外需要 Ollama API 语义（推理参数、num_ctx）时做转换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Use LM Studio models with anything that speaks the Ollama API.**
> L18: - **Every Ollama endpoint:** chat, generate, embeddings, tags, ps, show, pull, create, copy, delete, blobs.
> L23: - **Passthrough:** `/v1/*` and `/api/v1/*` go to LM Studio, model name remapped. Anthropic Messages and OpenAI Resp

## 星数曲线

```mermaid
xychart-beta
    title "uwuclxdy/ollama-lmstudio-proxy 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-09", "2026-12-12"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-13 34 → 2026-12-12 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ff0605bd5487` · [字段定义](../../DATASET.md)*
