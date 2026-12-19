# nshkrdotcom/gemini_ex

⭐ 36 · Elixir · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nshkrdotcom/gemini_ex) · 个人维护

**Elixir 开发者的 Google Gemini API 客户端库**

面向 Elixir/Erlang 生态的 Gemini API 客户端库，同时支持 AI Studio API key 与 Vertex AI OAuth/服务账号双认证，并支持 ADC 自动发现凭据。提供自动工具调用循环、SSE 流式、WebSocket Live API、结构化输出、上下文缓存、文件与 RAG 存储、批量与微调接口、Imagen/Veo 图像视频生成、内置限流与遥测。通过 Hex.pm 依赖引入，需 Elixir 1.17+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双认证支持：Gemini API key 与 Vertex AI OAuth/服务账号
- 自动多轮工具调用循环与 Gemini 3 内置工具（搜索/URL/代码执行）
- SSE 流式与 WebSocket Live API 双向实时会话
- 内置限流、重试、并发门控与遥测

## 适用场景

- 在 Elixir 应用中调用 Gemini 生成文本与结构化 JSON
- 构建需要多轮工具调用的 Agent 后端
- 用 Vertex AI 服务账号在 GCP 中接入 Gemini
- 通过 Live API 实现实时语音/视频会话

## 场景标签

 · 领域:LLM 基础设施/API 客户端

## 证据(README 行号)

> L12: A comprehensive Elixir client for Google's Gemini AI API with dual authentication support, advanced streaming capab
> L58: Add `gemini` to your list of dependencies in `mix.exs`:
> L63:     {:gemini_ex, "~> 0.19.1"}

## 星数曲线

```mermaid
xychart-beta
    title "nshkrdotcom/gemini_ex 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-05", "2026-12-15", "2026-12-19"]
    y-axis "stars" 35 --> 38
    line [36, 37, 36, 36]
```

2026-11-20 36 → 2026-12-19 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `787a22aefabe` · [字段定义](../../DATASET.md)*
