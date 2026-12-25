# anasfik/openai

⭐ 666 · Dart · MIT · 推送 2026-12-21 · [GitHub](https://github.com/anasfik/openai) · [官网](https://pub.dev/packages/dart_openai) · 个人维护

**给 Dart/Flutter 开发者接入 OpenAI API 的类型化 SDK**

非官方的 Dart/Flutter OpenAI API SDK，提供各主要 API 面的类型化客户端：Responses、Chat Completions、Realtime、Batch、Fine-tuning、Vector Stores、Evals、Administration 等，可编译运行于 Android、iOS、macOS、Linux、Windows、web 与服务端 Dart。支持 SSE 流式、自动重试与指数退避、流空闲看门狗、跨平台文件上传、类型化异常与跨提供商错误归一化；每个客户端实例可独立配置，支持 Azure 与 OpenAI 兼容后端。通过 pub.dev 分发，MIT 许可。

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

- 覆盖 Responses、Chat、Realtime、Batch、Fine-tuning、Vector Stores 等 API 面
- 单一 SSE 引擎支持全部流式端点，含空闲看门狗与超时异常
- 自动重试（指数退避+抖动，优先 Retry-After）与配额可观测
- 兼容任何实现 OpenAI wire format 的提供商，支持 Azure 配置

## 适用场景

- 在 Flutter 应用中调用 OpenAI 聊天、图像、语音接口
- 同时接入多个 OpenAI 兼容后端（自用 key、Azure 资源）
- 服务端 Dart 程序中做批处理、微调与向量存储管理

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L9: Unofficial Dart/Flutter SDK for the OpenAI API. Typed clients for every major API surface: Responses, Chat Completio
> L53: Works with any provider that implements the OpenAI wire format: DeepSeek, LM Studio, Ollama, Groq, Together, Azure 

## 星数曲线

```mermaid
xychart-beta
    title "anasfik/openai 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-21", "2026-12-25"]
    y-axis "stars" 663 --> 668
    line [664, 665, 666, 665, 666, 667, 666, 666]
```

2026-11-26 664 → 2026-12-25 666（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `af10b2e88fd8` · [字段定义](../../DATASET.md)*
