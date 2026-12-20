# doganarif/fastapi-ai-sdk

⭐ 62 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/doganarif/fastapi-ai-sdk) · 个人维护

**帮助 FastAPI 开发者向后端接入 Vercel AI SDK 流式协议的辅助库**

一个 Python 辅助库，为 FastAPI 应用实现 Vercel AI SDK 后端协议，将 AI 响应以 SSE 形式流式传输到 Next.js 前端。提供 AIStreamBuilder 构造器、@ai_endpoint/@streaming_endpoint/@tool_endpoint 装饰器，支持消息生命周期、文本流、推理、工具调用、结构化 data-* 事件等全部 AI SDK 事件类型，所有事件用 Pydantic 做类型校验。通过 pip 安装，需 Python 3.9+ 与 FastAPI，MIT 许可，个人维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现完整 Vercel AI SDK 协议规范的事件类型（含 reasoning、tool-call、data-* 事件）
- Pydantic 全量类型标注与校验
- AIStreamBuilder 构造器与 ai_endpoint/streaming_endpoint/tool_endpoint 装饰器
- 内置 SSE 流式传输与 Next.js useChat 前端集成示例

## 适用场景

- 让 FastAPI 后端与 Next.js 前端的 useChat 流式对接
- 在 Python 后端实现 AI 工具调用（tool call）端点
- 向 AI SDK 前端流式输出推理（reasoning）内容

## 场景标签

 · 领域:LLM 基础设施/后端集成

## 证据(README 行号)

> L10: A Pythonic helper library for building FastAPI applications that integrate with the Vercel AI SDK. This library pro
> L14: - **Full Vercel AI SDK Compatibility** - Implements the complete AI SDK protocol specification

## 星数曲线

```mermaid
xychart-beta
    title "doganarif/fastapi-ai-sdk 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 61 --> 63
    line [62, 62]
```

2026-11-21 62 → 2026-12-20 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e0b1a45d2342` · [字段定义](../../DATASET.md)*
