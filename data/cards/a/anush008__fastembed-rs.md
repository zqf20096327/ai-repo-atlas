# anush008/fastembed-rs

⭐ 1,082 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/anush008/fastembed-rs) · [官网](https://docs.rs/fastembed) · 个人维护

**Rust 本地嵌入向量与重排生成库**

在本地生成文本/图像向量嵌入、稀疏嵌入、ColBERT 多向量与重排结果的 Rust 库。基于 ort 做 ONNX 推理，使用 huggingface/tokenizers 编码，同步调用无需 Tokio 运行时。内置数十个文本嵌入模型、稀疏/晚交互/图像模型与重排模型，部分模型提供量化变体；支持加载自导出的 ONNX 模型、Matryoshka 截短输出维度，并提供内存相似度检索辅助函数。通过 cargo 安装，可按 feature 启用 candle 后端（Qwen3、BERT、Metal/CUDA 设备）。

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

- 本地生成文本/图像嵌入、稀疏嵌入、ColBERT 多向量与重排结果，基于 ONNX 推理
- 支持量化（Q/Q4）与 GGUF 模型加载，Matryoshka 截短输出维度
- query_embed/passage_embed 自动添加检索前缀，token_counts 辅助长文本分块
- 通过 feature flag 启用 candle 后端与 Metal/CUDA 设备

## 适用场景

- 为 RAG 流水线在本地生成文档与查询向量
- 对检索候选结果做本地重排
- 在无 GPU 环境用 CPU 运行嵌入模型

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L2:  Rust library for generating vector embeddings, reranking locally!
> L8: - Uses @pykeio/ort for performant ONNX inference.
> L93: - **BAAI/bge-reranker-base** `RerankerModel::BGERerankerBase` - Default

## 星数曲线

```mermaid
xychart-beta
    title "anush008/fastembed-rs 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1066 --> 1083
    line [1067, 1069, 1070, 1073, 1072, 1075, 1076, 1077, 1076, 1075, 1076, 1077, 1078, 1080, 1082, 1082]
```

2026-12-03 1,067 → 2027-01-02 1,082（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `67d795ed1ed0` · [字段定义](../../DATASET.md)*
