# Harry-2546/url-date-slash-restore

⭐ 22 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Harry-2546/url-date-slash-restore) · 个人维护

**修复 LLM 复制 URL 时改写日期斜杠导致 404 的库与代理**

针对部分模型（README 记录 Qwen 系列）复制 URL 时把 `/2026/12/09/` 改写为 `/2026-12-09/` 导致 404 的问题，提供 Python 库与反向代理：从请求的对话内容中索引真实 URL，当模型输出仅在日期分隔符上不同的 URL 时按原文还原，覆盖回复文本与 tool-call 参数，支持流式输出。库无依赖，代理置于 vLLM/SGLang/llama.cpp/Ollama 等 `/v1` 服务器之前；另提供 Open WebUI filter、LiteLLM callback、vLLM ASGI 中间件、Pydantic AI/LangChain 集成及 Qwen Code hook 等接入方式。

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

- 库无依赖，支持纯文本、JSON 工具参数与 OpenAI/Anthropic 三种 API 格式（含流式）
- 反向代理置于 vLLM/SGLang/llama.cpp/Ollama 前，代理端不改客户端
- vLLM ASGI 中间件、LiteLLM callback、Open WebUI filter 等多种部署形态
- 还原仅在全部条件满足时触发，thinking/reasoning 字段不改动

## 适用场景

- agent 抓取网页时避免模型改写搜索结果中的日期型 URL
- 为本地推理服务器（vLLM/Ollama 等）加一层 URL 修复代理
- Qwen Code 中在工具执行前修复被改写的 tool-call 参数

## 场景标签

 · 领域:LLM 基础设施/推理接入

## 证据(README 行号)

> L51: - **Proxy**: a reverse proxy you put in front of vLLM, SGLang, llama.cpp,
> L53:  agent works with it unchanged; you only change its base URL.
> L56: - **vLLM middleware**: the same repair inside vLLM's own server, no extra

## 星数曲线

```mermaid
xychart-beta
    title "Harry-2546/url-date-slash-restore 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 23
    line [10, 12, 17, 22, 22]
```

2026-12-18 10 → 2026-12-23 22（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6737c7936725` · [字段定义](../../DATASET.md)*
