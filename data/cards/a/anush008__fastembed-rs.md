# anush008/fastembed-rs

⭐ 1,076 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/anush008/fastembed-rs) · [官网](https://docs.rs/fastembed) · 个人维护

**Rust 库：本地生成文本/图像向量嵌入与重排序**

以 Rust crate 形式提供本地嵌入与重排序能力：默认基于 ONNX 运行时（ort）推理，配合 Hugging Face tokenizers 做编码，同步调用无需 Tokio 运行时。支持 30+ 文本嵌入模型、稀疏嵌入、图像嵌入（CLIP 等）与 4 个重排模型，部分模型提供量化版本；另有 qwen3/nomic-v2-moe/bert-text/embeddinggemma-2 等 feature 开启的 candle 后端，可通过 Metal/CUDA/DirectML 指定设备。模型首次使用时下载并缓存，支持从本地模型文件加载。安装为 cargo add fastembed。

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

- 文本/稀疏/图像嵌入与候选重排序四类能力，含 30+ 支持模型列表
- 基于 ort 的 ONNX 推理，支持 Metal/CUDA/DirectML 与自动设备选择
- 模型下载后缓存运行，可用 try_new_from_user_defined 加载本地模型文件
- 内置 similarity 模块做余弦相似度与 top_k 内存检索

## 适用场景

- 在 Rust 项目中为 RAG 流程生成文本向量
- 为图文检索生成图像与文本嵌入
- 对检索候选做本地重排序
- 受限网络下通过 HF_ENDPOINT 镜像下载模型

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L2:  Rust library for generating vector embeddings, reranking locally!
> L8: - Uses @pykeio/ort for performant ONNX inference.
> L17: ## Supported Models

## 星数曲线

```mermaid
xychart-beta
    title "anush008/fastembed-rs 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1051 --> 1079
    line [1053, 1055, 1059, 1060, 1061, 1062, 1065, 1067, 1069, 1070, 1073, 1072, 1075, 1076, 1077, 1076, 1075, 1076, 1076]
```

2026-11-24 1,053 → 2026-12-23 1,076（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f1fa0f44c657` · [字段定义](../../DATASET.md)*
