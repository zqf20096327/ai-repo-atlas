# awaescher/OllamaSharp

⭐ 1,424 · C# · MIT · 推送 2026-12-20 · [GitHub](https://github.com/awaescher/OllamaSharp) · [官网](https://www.nuget.org/packages/OllamaSharp) · 个人维护

**给 .NET 开发者提供 Ollama API 的客户端绑定库**

OllamaSharp 为 Ollama API 提供 .NET 绑定，支持本地与远程连接。覆盖全部 Ollama API 端点（对话、嵌入、模型列表、拉取/创建模型等），提供流式响应、拉取进度反馈、基于 source generators 的工具调用、视觉模型多模态与 Native AOT 支持。实现 Microsoft.Extensions.AI 的 IChatClient 与 IEmbeddingGenerator 接口，被 Microsoft Semantic Kernel、.NET Aspire 使用。README 含库选型指南段落与仓库内示例应用。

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

- 覆盖全部 Ollama API 端点，含模型管理与使用信息
- 流式响应与模型拉取进度实时反馈
- 实现 Microsoft.Extensions.AI 的 IChatClient/IEmbeddingGenerator 接口
- 支持视觉模型、工具调用（source generators）与 Native AOT

## 适用场景

- 在 C#/.NET 应用中调用本地 Ollama 模型进行对话与生成
- 在代码中管理 Ollama 模型（列表、拉取、删除等）
- 通过 Microsoft.Extensions.AI 抽象统一切换不同聊天提供方
- 构建带工具调用与历史跟踪的对话应用

## 场景标签

 · 领域:LLM 基础设施/客户端 SDK

## 证据(README 行号)

> L7: OllamaSharp provides .NET bindings for the Ollama API, simplifying interactions with Ollama both locally and remotel
> L14: - **Reliability**: Powering Microsoft Semantic Kernel, .NET Aspire and Microsoft.Extensions.AI
> L134: OllamaSharp is the first full implementation of their `IChatClient` and `IEmbeddingGenerator` that makes it possib

## 星数曲线

```mermaid
xychart-beta
    title "awaescher/OllamaSharp 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1413 --> 1425
    line [1416, 1417, 1418, 1417, 1416, 1415, 1414, 1415, 1416, 1417, 1418, 1419, 1422, 1421, 1422, 1423, 1424, 1424]
```

2026-11-25 1,416 → 2026-12-24 1,424（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bba5ada90527` · [字段定义](../../DATASET.md)*
