# elbruno/elbruno.localembeddings

⭐ 47 · C# · MIT · 推送 2026-11-18 · [GitHub](https://github.com/elbruno/elbruno.localembeddings) · 个人维护

**给 .NET 开发者的本地 ONNX 文本嵌入生成库**

基于 ONNX Runtime 与 Microsoft.Extensions.AI 抽象的 .NET 库，在本机生成文本嵌入，无需外部 API 调用。以 NuGet 包分发（核心包及 Harrier、EmbeddingGemma、Kernel Memory、VectorData、Blazor 组件、NPU 等配套包），实现 IEmbeddingGenerator 接口，支持 HuggingFace sentence-transformer 模型下载与本地缓存、DI 集成、余弦相似度与语义搜索辅助方法，提供批量与线程安全生成。限制：.NET Framework 需 64 位进程，Windows 需 VC++ 运行库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 ONNX 推理生成文本嵌入，无需外部 API 调用
- 实现 Microsoft.Extensions.AI 的 IEmbeddingGenerator 接口，支持 DI
- 支持 Harrier、EmbeddingGemma 2 及 HuggingFace sentence-transformer 模型
- 提供 Kernel Memory/VectorData 适配与 9 个 Blazor 组件

## 适用场景

- 在 .NET 应用中离线生成文本嵌入
- 不依赖云服务的 RAG 语义搜索
- 接入 Kernel Memory 或 Microsoft.Extensions.VectorData 构建检索管线

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L10: A .NET library for generating text embeddings locally using ONNX Runtime and Microsoft.Extensions.AI abstractions —
> L22: - **Local Embedding Generation** — Run inference entirely on your machine using ONNX Runtime
> L24: - **Microsoft.Extensions.AI Integration** — Implements `IEmbeddingGenerator<string, Embedding<float>>`

## 星数曲线

```mermaid
xychart-beta
    title "elbruno/elbruno.localembeddings 星数(近 7 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-22", "2026-12-03"]
    y-axis "stars" 41 --> 48
    line [43, 42, 44, 45, 46, 47, 47]
```

2026-10-31 43 → 2026-12-03 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `6667400b797e` · [字段定义](../../DATASET.md)*
