# anush008/fastembed-rs

⭐ 1,076 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/anush008/fastembed-rs) · [官网](https://docs.rs/fastembed) · 个人维护

**本地生成向量嵌入与重排序的 Rust 库**

面向 Rust 开发者的嵌入与重排序库，无需 Tokio 运行时即可同步调用。基于 ort 做 ONNX 推理、Hugging Face tokenizers 做编码，内置 30+ 文本嵌入模型、稀疏嵌入、图像嵌入与 4 个重排序模型，含量化变体；另通过 candle 后端 feature 提供 Qwen3、BERT、BGE-M3 等模型，并支持 Metal/CUDA/DirectML 执行提供者。模型首次使用时下载并缓存，也可从本地模型文件加载。Apache 2.0 许可。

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

- 本地运行文本/稀疏/图像嵌入与重排序，多语言模型覆盖中英文与代码
- 提供量化（Q/GGUF/4-bit）模型变体，支持从本地模型文件加载
- similarity 模块内置余弦相似度与 top-k 检索，内存搜索无需额外依赖
- Metal/CUDA/DirectML 执行提供者与自动设备选择策略

## 适用场景

- 在 Rust 服务中本地生成文本向量用于 RAG 检索
- 对候选文档做重排序提升检索顺序
- 构建图像到文本的跨模态搜索
- 受限网络下通过 HF_ENDPOINT 镜像下载模型

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L2:  Rust library for generating vector embeddings, reranking locally!
> L8: - Uses @pykeio/ort for performant ONNX inference.
> L96: cargo add fastembed

## 星数曲线

```mermaid
xychart-beta
    title "anush008/fastembed-rs 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1050 --> 1079
    line [1053, 1052, 1053, 1055, 1059, 1060, 1061, 1062, 1065, 1067, 1069, 1070, 1073, 1072, 1075, 1076, 1077, 1077]
```

2026-11-18 1,053 → 2026-12-17 1,077（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ccf59d7c9969` · [字段定义](../../DATASET.md)*
