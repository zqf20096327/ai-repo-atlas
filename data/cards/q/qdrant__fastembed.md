# qdrant/fastembed

⭐ 3,326 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/qdrant/fastembed) · [官网](https://qdrant.github.io/fastembed/) · 组织维护

**轻量 Python 嵌入生成库：文本/图像/多模态向量化与重排**

基于 ONNX Runtime 的 Python 嵌入生成库，无需 GPU 即可运行，不下载 PyTorch 依赖。提供稠密文本嵌入、稀疏嵌入（SPLADE++）、Late interaction 模型（ColBERT）、图像嵌入、ColPali 多模态嵌入及交叉编码重排器；支持加载列表外模型与查询/段落前缀。提供 fastembed-gpu 包以启用 GPU，并支持 Apple Silicon 上通过 CoreML 运行 TextEmbedding。与 Qdrant 客户端配合使用的安装路径亦在文档中给出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持稠密/稀疏/Late interaction/图像/多模态嵌入及重排器
- 基于 ONNX Runtime，不依赖 PyTorch，可运行于 serverless 环境
- 可选 fastembed-gpu 包支持 CUDA GPU 与 Apple Silicon CoreML
- 支持加载模型列表之外的模型

## 适用场景

- 为检索与 RAG 流程生成文本向量
- 为图像与文档页面生成多模态嵌入
- 在无 GPU 的 serverless 环境中运行嵌入生成

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: FastEmbed is a lightweight, fast, Python library built for embedding generation. We support popular text models. Ple
> L35: Fastembed supports a variety of models for different tasks and modalities.

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/fastembed 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3256 --> 3332
    line [3262, 3286, 3291, 3294, 3299, 3300, 3302, 3306, 3307, 3308, 3313, 3314, 3315, 3317, 3322, 3325, 3326, 3326]
```

2026-11-07 3,262 → 2026-12-07 3,326（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2cbe30226d96` · [字段定义](../../DATASET.md)*
