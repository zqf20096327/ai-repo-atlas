# anasfik/openai

⭐ 666 · Dart · MIT · 推送 2027-01-01 · [GitHub](https://github.com/anasfik/openai) · [官网](https://pub.dev/packages/dart_openai) · 个人维护

**Dart/Flutter 开发者的非官方 OpenAI API 类型化 SDK**

为 Dart/Flutter 提供的非官方 OpenAI API SDK，类型化客户端覆盖 Responses、Chat Completions、Realtime、Batch、Fine-tuning、Vector Stores、Evals、Administration 等 API 面，支持 Android/iOS/macOS/Linux/Windows/web 与服务端 Dart。内置 SSE 流式引擎、工具调用、多模态接口、自动重试（指数退避与 Retry-After 优先）、流式空闲看门狗与跨提供商的错误归一化。每个客户端实例可独立配置 apiKey/baseUrl，可并行接入 Azure 或 OpenAI 兼容服务。不计划支持 Assistants v1/Threads 与 beta Agents API。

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

- 类型化客户端覆盖 OpenAPI 2.3.0 规范的全部 API 面（含流式、工具调用、多模态）
- 多客户端实例并行配置，支持 Azure 与任何 OpenAI wire format 兼容提供商
- 自动重试（指数退避+jitter）、流式空闲看门狗、配额可观测
- 跨提供商错误负载归一化为 RequestFailedException

## 适用场景

- 在 Flutter 移动/Web 应用中调用 OpenAI 或兼容 API 的聊天、语音、图像接口
- 同一应用并行接入多个 OpenAI 兼容提供商或 Azure 资源
- 对批处理、微调、向量存储、评测等 API 做 Dart 侧集成

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L9: Unofficial Dart/Flutter SDK for the OpenAI API. Typed clients for every major API surface: Responses, Chat Completio
> L44: Every `OpenAIClient` owns its configuration. Run several accounts, Azure resources, or OpenAI-compatible providers 
> L53: Works with any provider that implements the OpenAI wire format: DeepSeek, LM Studio, Ollama, Groq, Together, Azure 

## 星数曲线

```mermaid
xychart-beta
    title "anasfik/openai 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-21", "2027-01-02"]
    y-axis "stars" 665 --> 668
    line [666, 667, 666, 666]
```

2026-12-04 666 → 2027-01-02 666（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `333ee8400fda` · [字段定义](../../DATASET.md)*
