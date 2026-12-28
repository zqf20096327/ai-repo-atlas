# nshkrdotcom/gemini_ex

⭐ 36 · Elixir · MIT · 推送 2026-12-26 · [GitHub](https://github.com/nshkrdotcom/gemini_ex) · 个人维护

**面向 Elixir 开发者的 Google Gemini API 客户端库**

Google Gemini API 的 Elixir 客户端，同时支持 AI Studio API key 与 Vertex AI OAuth/服务账号双认证。提供自动多轮工具调用循环、SSE 流式输出、WebSocket 实时会话、结构化 JSON 输出、上下文缓存、文件与 RAG 存储 API、批量请求、微调管理、Imagen/Veo 图像视频生成及内置遥测与限流。通过 mix.exs 依赖引入，要求 Elixir 1.17 及以上。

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

- 自动多轮工具调用循环与 Gemini 3 内置工具（Google Search、URL Context、Code Execution）
- AI Studio 与 Vertex AI 双认证，含 ADC 自动发现与容器凭据支持
- SSE 流式与 WebSocket Live API 双向实时会话
- 内置限流、重试、并发门控与遥测

## 适用场景

- 在 Elixir/Phoenix 应用中接入 Gemini 生成文本与结构化输出
- 为应用构建多轮工具调用 Agent 流程
- 通过 Files API 与 File Search Stores 实现多模态与 RAG 工作流
- 利用 Live API 构建实时语音交互功能

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: A comprehensive Elixir client for Google's Gemini AI API with dual authentication support, advanced streaming capab
> L16: - **Dual Authentication**: Seamless support for both Gemini API keys and Vertex AI OAuth/Service Accounts

## 星数曲线

```mermaid
xychart-beta
    title "nshkrdotcom/gemini_ex 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-15", "2026-12-21", "2026-12-25", "2026-12-28"]
    y-axis "stars" 35 --> 38
    line [36, 37, 36, 37, 36, 36]
```

2026-11-29 36 → 2026-12-28 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `20d47f95f25a` · [字段定义](../../DATASET.md)*
