# Harry-2546/url-date-slash-restore

⭐ 21 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Harry-2546/url-date-slash-restore) · 个人维护

**修复 LLM 复制 URL 时日期斜杠被改写导致 404 的 Python 库与代理**

针对部分模型（README 记录 Qwen 系列在 vLLM/SGLang/GGUF 后端出现）在复制 URL 时把 /2026/12/09/ 改写为 /2026-12-09/ 的问题，提供零依赖 Python 库与反向代理：从请求消息中收集真实 URL 作为来源，对回复文本和 tool-call 参数中仅日期分隔符不同的 URL 进行还原。支持 OpenAI Chat Completions/Responses 与 Anthropic Messages 三种 API（含流式），并提供 Open WebUI、LiteLLM、Pydantic AI、LangChain、vLLM 中间件、Dify 插件、Qwen Code hook 等多种集成形态。限制：Ollama 仅修复其 OpenAI 兼容 API，原生 API 原样透传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 修复回复文本与 tool-call 参数中被改写的日期型 URL，支持流式输出
- 反向代理形式部署在 vLLM/SGLang/llama.cpp/Ollama 等 /v1 服务器前，agent 仅改 base URL
- 多种集成形态：LiteLLM 回调、vLLM ASGI 中间件、Pydantic AI 能力、LangChain 中间件、Dify 插件、Qwen Code hook
- 来源索引仅来自请求内容（system/工具结果可信，用户消息不可信），请求间不存储状态

## 适用场景

- 给 agent 加一层代理，避免模型抓取被改写后 404 的搜索结果 URL
- 在 vLLM 服务器内以内置中间件方式修复 tool-call 参数
- 通过 LiteLLM/Open WebUI 集成修复聊天应用回复中的链接

## 场景标签

 · 领域:LLM 基础设施/模型输出后处理

## 证据(README 行号)

> L43: Then change your agent's base URL from the model server to the proxy:
> L51: - **Proxy**: a reverse proxy you put in front of vLLM, SGLang, llama.cpp,
> L52:  Ollama or any `/v1` server, for agents that speak any of those APIs. Any

## 星数曲线

```mermaid
xychart-beta
    title "Harry-2546/url-date-slash-restore 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 23
    line [10, 12, 17, 22, 21, 21]
```

2026-12-18 10 → 2026-12-28 21（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e6cc0f800f5c` · [字段定义](../../DATASET.md)*
