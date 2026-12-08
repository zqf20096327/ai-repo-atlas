# starlinghq/starling

⭐ 165 · C# · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/starlinghq/starling) · [官网](https://starling.rocks) · 个人维护

**.NET 开发者的本地 AI 推理 NuGet 库：无需 Python 与 API key**

Starling 将开源模型封装为 NuGet 库，覆盖文本嵌入、零样本实体抽取、图文视频搜索与流式聊天，在 ONNX Runtime 上以 CPU 或 CUDA 运行，并通过 Microsoft.Extensions.AI 的 IEmbeddingGenerator/IChatClient 接口暴露，托管 API 代码可一行切换到本地模型。每个模型固定到上游 commit、SHA-256 校验，发布前与原 PyTorch 实现做数值对齐；十二站交付流水线含门禁与回归测试。Stable 的 CUDA 基准仅在 Linux x64 RTX 3090 上验证，其他 GPU 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型以 NuGet 包分发，接 IEmbeddingGenerator/IChatClient，一行切换本地/托管
- 无 Python sidecar、无 API key，下载权重后可完全离线运行
- 每个模型锁定上游 commit、SHA-256 校验，并与 PyTorch 参考实现做对齐门禁
- 提供十个完整示例：本地 RAG、多语言工单分诊、图文搜索、浏览器端 e5 搜索等

## 适用场景

- 在 .NET 应用中把托管嵌入/聊天 API 换成进程内本地模型
- 对 Markdown/文本文件夹做本地问答并输出来源
- 用文本查询检索本地照片与视频
- 多语言工单的自动路由与实体抽取

## 场景标签

`RAG` `语义搜索` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L3: **Local AI in .NET, with no Python sidecar and no API key.**
> L13: Starling packages open models as ordinary NuGet libraries: embeddings, entity extraction, image and video search, a
> L83: Requires the .NET 10 SDK. Multilingual semantic search in four commands:

## 星数曲线

```mermaid
xychart-beta
    title "starlinghq/starling 星数(近 17 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 257
    line [3, 95, 102, 143, 169, 168, 211, 216, 234, 232, 201, 198, 197, 172, 166, 165, 165]
```

2026-11-13 3 → 2026-12-08 165（+162）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `624d8521425b` · [字段定义](../../DATASET.md)*
