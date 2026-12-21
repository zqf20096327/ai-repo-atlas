# Harry-2546/url-date-slash-restore

⭐ 22 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Harry-2546/url-date-slash-restore) · 个人维护

**修复 LLM 抄写 URL 时日期斜杠被改写的 Python 库与代理**

针对部分 LLM 在复制 URL 时把 `/2026/12/09/` 改写成 `/2026-12-09/` 导致 404 的问题，提供无依赖的 Python 库与反向代理：库可处理纯文本、JSON 工具参数及 OpenAI/Anthropic 格式的普通与流式响应；代理置于 vLLM/SGLang/llama.cpp/Ollama 等模型服务器前，客户端只改 base URL 即可使用。修复仅在 URL 唯一匹配对话中的可信来源、主机一致且分隔符位于日期内时发生；限制包括只修复对话中出现过的 URL、最多暂存 8 KiB 进行中的 URL、修复后非流式 logprobs 置空。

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

- 无依赖 Python 库：处理纯文本、JSON 工具参数与流式响应
- 反向代理支持 OpenAI Chat Completions/Responses 与 Anthropic Messages API，流式保持流式
- Open WebUI 过滤器与 LiteLLM callback 两种集成形式
- 修复规则含可信来源、唯一匹配、日期形状与方向判定，决策可记录到 JSONL 日志

## 适用场景

- 给走 vLLM/llama.cpp 等本地模型的 agent 挂一层代理，拦截抄错的 URL
- 在 Open WebUI 中修复模型回复里损坏的文章链接
- 通过 LiteLLM 的 agent 在不增加第二个代理的情况下启用修复

## 场景标签

 · 领域:LLM 基础设施/代理与可靠性工具

## 证据(README 行号)

> L51: - **Proxy**: a reverse proxy you put in front of vLLM, SGLang, llama.cpp,
> L53:  agent works with it unchanged; you only change its base URL.

## 星数曲线

```mermaid
xychart-beta
    title "Harry-2546/url-date-slash-restore 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 9 --> 23
    line [10, 12, 17, 22]
```

2026-12-18 10 → 2026-12-21 22（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7bb30de80898` · [字段定义](../../DATASET.md)*
