# rryam/LumoKit

⭐ 130 · Swift · MIT · 推送 2026-11-28 · [GitHub](https://github.com/rryam/LumoKit) · 个人维护

**Swift 端侧 RAG 库：文档解析入库与语义检索**

一个 Swift Package，用于在 iOS/macOS 设备端构建检索增强生成（RAG）工作流：通过 PicoDocs 解析 PDF/Markdown/HTML/文本，支持句子、段落与语义三种分块策略及可配置重叠，再经 VecturaKit 完成向量索引与语义搜索。提供异步 API 与索引重置、分块删除、按需重建等数据库管理能力，嵌入器可替换（NLContextualEmbedder、OpenAICompatibleEmbedder、MLXEmbedder 等）。要求 Swift 6.2+ 与 iOS 18+/macOS 15+，MIT 许可。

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

- PDF/Markdown/HTML/文本解析（PicoDocs）与向量索引、语义搜索（VecturaKit）端到端流水线
- 三种分块策略，语义分块按散文/代码/Markdown/混合内容分别处理
- 可替换嵌入器：NLContextualEmbedder、OpenAI 兼容嵌入器、MLX 嵌入器
- 搜索结果可携带来源元数据（URL、位置、内容类型）

## 适用场景

- 在 iOS/macOS 应用中为自有文档建本地知识库并语义搜索
- 对代码仓库与 Markdown 文档按结构分块后检索
- 文档删除后同步清理索引分块、维护向量库

## 场景标签

`RAG` `文档解析` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: LumoKit is a Swift package for building on-device **Retrieval-Augmented Generation (RAG)** workflows. It combines **
> L30: Source Document ──► PicoDocs parsing ──► LumoKit chunking ──► VecturaKit indexing ──► Semantic search

## 星数曲线

```mermaid
xychart-beta
    title "rryam/LumoKit 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-11-20", "2026-12-04"]
    y-axis "stars" 129 --> 132
    line [131, 130, 130]
```

2026-11-01 131 → 2026-12-04 130（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e35855bc9b47` · [字段定义](../../DATASET.md)*
