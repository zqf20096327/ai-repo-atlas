# openai/openai-dotnet

⭐ 2,741 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/openai/openai-dotnet) · [官网](https://www.nuget.org/packages/OpenAI) · 组织维护

**.NET 开发者接入 OpenAI API 的官方客户端库**

OpenAI 官方的 .NET 库，从 OpenAPI 规范生成（与 Microsoft 合作），提供对 OpenAI REST API 的访问。按功能域组织为 15 个命名空间与对应客户端类（Chat/Audio/Embeddings/Images/Realtime/FineTuning 等），每个同步方法均有异步变体，支持流式输出、工具/函数调用、结构化输出、聊天音频与依赖注入注册。通过 NuGet 分发，兼容 .NET Standard 2.0；实验性 API 需显式抑制编译器诊断。可自定义 base URL 连接 OpenAI 兼容端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个按功能域划分的客户端命名空间（Chat/Audio/Realtime/Evals 等）
- 所有同步方法提供异步变体，支持流式枚举响应块
- 内置工具/函数调用循环与结构化输出示例
- 支持自定义 base URL 连接 OpenAI 兼容 API 端点

## 适用场景

- 在 ASP.NET Core 应用中通过依赖注入集成聊天补全
- 在 .NET 项目中调用音频转录、图像生成等 OpenAI 能力
- 使用函数调用与结构化输出构建工具型应用
- 接入自托管的 OpenAI 兼容 LLM 端点

## 场景标签

 · 领域:LLM 基础设施/客户端 SDK

## 证据(README 行号)

> L5: The OpenAI .NET library provides convenient access to the OpenAI REST API from .NET applications.
> L61: |Namespace|Client class|

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-dotnet 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2718 --> 2743
    line [2720, 2723, 2727, 2728, 2729, 2728, 2729, 2730, 2732, 2735, 2736, 2739, 2738, 2739, 2740, 2741, 2741]
```

2026-11-25 2,720 → 2026-12-24 2,741（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `53f7f13408dd` · [字段定义](../../DATASET.md)*
