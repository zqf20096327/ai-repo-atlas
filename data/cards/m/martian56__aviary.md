# martian56/aviary

⭐ 17 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/martian56/aviary) · 个人维护

**给 Raven 开发者的统一多供应商 LLM chat API 客户端库**

Raven 语言的 LLM 客户端库：以 provider/model 形式的模型字符串统一多家供应商的 chat-completion 调用，改一个字符串即可切换端点。提供 complete/ask 一步调用、complete_stream 流式输出与 CancelToken 中途取消、builder 式 ChatRequest、基于 JSON Schema 的工具调用，以及瞬时错误指数退避重试与 Anthropic prompt caching 标记。纯 Raven 实现（std.http/std.json），无原生依赖，需 Raven ≥3.11.0；需请求签名 AWS Bedrock 与 Google Vertex 暂不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 chat-completion API，改模型字符串即可切换 17 个以上 provider 前缀
- 流式输出、CancelToken 取消与瞬时错误指数退避重试
- Anthropic prompt caching 标记与 cache_read/cache_write token 统计
- custom 前缀可接入任意 OpenAI 兼容服务

## 适用场景

- 在 Raven 项目中以同一套代码调用不同 LLM 供应商
- 通过本地 Ollama 无 key 调用本地模型
- 为应用搭建流式对话与工具调用能力，UI 中途取消仍保留部分回复

## 场景标签

 · 领域:LLM 基础设施/客户端库

## 证据(README 行号)

> L5: One chat-completion API across many LLM providers, for
> L7: neutral request and reply; switch providers by changing the model string.
> L41: Every request names its model as `provider/model`. The provider before the

## 星数曲线

```mermaid
xychart-beta
    title "martian56/aviary 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-03 17 → 2027-01-01 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `abea677ebd54` · [字段定义](../../DATASET.md)*
