# anush008/fastembed-rs

⭐ 1,077 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/anush008/fastembed-rs) · [官网](https://docs.rs/fastembed) · 个人维护

**Rust 本地向量嵌入与重排序库**

Rust 库，用于在本地生成向量嵌入并执行重排序：支持文本/图像/稀疏嵌入与候选重排序，基于 ort 做 ONNX 推理、Hugging Face tokenizers 做编码，同步调用无需 Tokio 运行时。内置相似度搜索辅助函数，大规模语料可推送到 Qdrant 等向量引擎。面向 Rust 开发者构建检索/检索增强生成场景。通过 cargo 安装，模型首次使用时下载并缓存，支持量化模型、本地模型文件加载，以及 metal/cuda/directml 等执行后端。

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

- 本地生成文本/图像/稀疏向量嵌入，无需外部 API
- 支持 4 组重排序模型与内置 cosine_similarity/top_k 相似度搜索
- 多种量化模型版本，支持 GGUF 量化权重加载
- 可选 metal/CUDA/DirectML/CoreML 执行后端与自动设备选择

## 适用场景

- 为 RAG 管道在本地生成文本与图像向量嵌入
- 对检索候选做本地重排序
- 受限网络环境下用 HF_ENDPOINT 镜像下载模型

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L2:  Rust library for generating vector embeddings, reranking locally!
> L8: - Uses @pykeio/ort for performant ONNX inference.
> L97: cargo add fastembed

## 星数曲线

```mermaid
xychart-beta
    title "anush008/fastembed-rs 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 1053 --> 1079
    line [1055, 1059, 1060, 1061, 1062, 1065, 1067, 1069, 1070, 1073, 1072, 1075, 1076, 1077, 1076, 1075, 1076, 1076]
```

2026-11-25 1,055 → 2026-12-24 1,076（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bd2dadddf5d7` · [字段定义](../../DATASET.md)*
