# anush008/fastembed-rs

⭐ 1,075 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/anush008/fastembed-rs) · [官网](https://docs.rs/fastembed) · 个人维护

**Rust 本地向量嵌入与重排库**

面向 Rust 开发者的本地推理库，通过 ONNX（ort）与可选 candle 后端生成文本/图像/稀疏嵌入，并对候选做重排。同步接口无需 Tokio 运行时，模型首次使用时下载并缓存，也可从本地文件加载。内置相似度打分与 top_k 辅助函数支持内存检索，大规模语料需外接向量搜索引擎。支持 Metal/CUDA/DirectML 执行提供器、量化模型与多语言、代码、多模态嵌入模型。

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

- 支持文本、稀疏、图像嵌入与重排四类模型，含 BGE/Jina/Nomic/Qwen3 等
- 同步 API 无需 Tokio 运行时；模型首次使用后缓存，离线加载本地模型文件
- 相似度模块提供 cosine_similarity 与 top_k 内存检索
- 支持 Metal、CUDA、DirectML、CoreML 自动设备选择与量化模型

## 适用场景

- 为 Rust 应用在本地生成文本或图像向量嵌入
- RAG 检索管线中对候选结果做重排
- 受限网络环境（配置 HF_ENDPOINT 镜像）下载模型
- 内存相似度搜索或写入 Qdrant 等向量库持久化

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L2:  Rust library for generating vector embeddings, reranking locally!
> L7: - Supports synchronous usage. No Tokio runtime needed.
> L8: - Uses @pykeio/ort for performant ONNX inference.

## 星数曲线

```mermaid
xychart-beta
    title "anush008/fastembed-rs 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1050 --> 1079
    line [1053, 1052, 1053, 1055, 1059, 1060, 1061, 1062, 1065, 1067, 1069, 1070, 1073, 1072, 1075, 1076, 1077, 1076, 1075]
```

2026-11-20 1,053 → 2026-12-19 1,075（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ef3dd0adbfc4` · [字段定义](../../DATASET.md)*
