# anush008/fastembed-rs

⭐ 1,083 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/anush008/fastembed-rs) · [官网](https://docs.rs/fastembed) · 个人维护 · 中文 README

**Rust 开发者在本地生成向量嵌入与重排序的库**

以 Rust 库形式提供的本地嵌入与重排序工具：默认通过 ort（ONNX Runtime 的 Rust 封装）执行推理，配合 Hugging Face tokenizers 做编码，支持同步调用、无需 Tokio 运行时。内置数十个文本/图像/稀疏/延迟交互/重排序模型枚举，部分模型提供 int8/fp16/4-bit 量化变体，并支持 Matryoshka 截短输出向量。文档提示超过 max_length（默认 512 token）的文本会被截断，需自行分块。安装方式为 cargo add fastembed。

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

- 文本/稀疏/ColBERT/图像/重排序五类模型的本地推理
- 基于 ort 的 ONNX 推理，同步使用无需 Tokio 运行时
- 多个模型提供 int8/fp16/4-bit 量化与 Matryoshka 截短向量
- token_counts 辅助检测超长文本并配合 text-splitter 分块

## 适用场景

- 为 RAG 检索管道在本地生成文档与查询向量
- 对检索结果用重排序模型二次排序
- 图像到文本的跨模态搜索场景

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L2:  Rust library for generating vector embeddings, reranking locally!
> L8: - Uses @pykeio/ort for performant ONNX inference.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `314fa8b34b73` · [字段定义](../../DATASET.md)*
