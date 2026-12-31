# StarlightSearch/EmbedAnything

⭐ 1,358 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/StarlightSearch/EmbedAnything) · [官网](https://embed-anything.com/) · 组织维护

**Rust 构建的多源多模态 embedding 生成与向量库索引流水线**

以 Rust 编写并通过 pyo3 提供 Python 绑定的嵌入流水线库：从文本、PDF、图片、音频、网页等来源生成 embedding，并以流式方式索引到向量数据库。后端支持 Candle、ONNX 及 Cohere 云模型，覆盖 dense、sparse、late-interaction 等类型，内置语义分块与 late-chunking。无需依赖 PyTorch，处理、索引与推理在不同线程分离以降低延迟。提供 Docker 镜像与 pip 安装，GPU 版本为单独包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多源多模态嵌入：PDF、txt、md、图片、音频、网页、视频
- Candle/ONNX/云模型三种后端，支持任意 Hugging Face 模型
- Vector Streaming：文件处理、索引与推理分线程运行
- 提供向量数据库适配器接口与预构建 Docker 镜像

## 适用场景

- 为 RAG 系统批量生成文档嵌入并写入向量库
- 本地运行 Hugging Face 嵌入模型处理多格式文件
- 从 AWS S3 直接读取文件建立检索索引
- 需要稀疏或 late-interaction 嵌入的混合检索场景

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L26: EmbedAnything is a minimalist, yet highly performant, modular, lightning-fast, lightweight, multisource, multimodal
> L50: - **Backend** : Supports Candle, ONNX and cloud models
> L225: pip install embed-anything

## 星数曲线

```mermaid
xychart-beta
    title "StarlightSearch/EmbedAnything 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1342 --> 1359
    line [1343, 1344, 1345, 1349, 1350, 1352, 1351, 1353, 1355, 1356, 1357, 1358, 1358]
```

2026-12-02 1,343 → 2026-12-31 1,358（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1fad311f4a77` · [字段定义](../../DATASET.md)*
