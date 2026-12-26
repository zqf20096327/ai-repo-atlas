# nshkrdotcom/gemini_ex

⭐ 36 · Elixir · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nshkrdotcom/gemini_ex) · 组织维护

**Elixir 开发者接入 Google Gemini API 的客户端库**

为 Elixir/BEAM 生态提供的 Gemini API 客户端库，同时支持 AI Studio API key 与 Vertex AI OAuth/服务账号两种认证。提供自动多轮工具调用循环、SSE 流式、WebSocket Live API、文件上传、RAG 存储、批量请求、微调管理、Imagen/Veo 图像视频生成、嵌入向量、上下文缓存、结构化 JSON 输出，内置限流重试与遥测。要求 Elixir 1.17+，通过 mix.exs 依赖引入。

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

- 双认证：Gemini API key 与 Vertex AI OAuth/服务账号/ADC
- 自动多轮工具调用循环与内置搜索/URL 上下文/代码执行工具
- SSE 流式与 WebSocket Live API 双向会话，含原生音频
- 内置限流、并发门控、重试与遥测

## 适用场景

- 在 Elixir 应用中生成文本与结构化 JSON 输出
- 构建带工具调用的多轮 Agent 流程
- 接入 Gemini Live 做实时语音/视频交互
- 通过 Files API 与 File Search Stores 搭建 RAG 工作流

## 场景标签

 · 领域:LLM 基础设施/API 客户端

## 证据(README 行号)

> L12: A comprehensive Elixir client for Google's Gemini AI API with dual authentication support, advanced streaming capab
> L18: - **Dual Authentication**: Seamless support for both Gemini API keys and Vertex AI OAuth/Service Accounts
> L56: Requires Elixir 1.17 or later (including the Altar dependency).

## 星数曲线

```mermaid
xychart-beta
    title "nshkrdotcom/gemini_ex 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-15", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 35 --> 38
    line [36, 37, 36, 37, 36, 36]
```

2026-11-27 36 → 2026-12-26 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f27856bb4235` · [字段定义](../../DATASET.md)*
