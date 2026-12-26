# qdrant/fastembed

⭐ 3,402 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/qdrant/fastembed) · [官网](https://qdrant.github.io/fastembed/) · 组织维护

**轻量 Python 嵌入生成库：为开发者本地生成文本/图像向量**

基于 ONNX Runtime 的 Python 嵌入生成库，无需 GPU 与 PyTorch 依赖，覆盖稠密文本、稀疏（SPLADE++）、后期交互（ColBERT/ColPali）、图像嵌入与交叉编码重排五类模型，默认模型为 MTEB 榜单中的 Flag Embedding。支持加载清单外模型、持久化模型缓存与离线加载、ONNX 线程与内存参数配置；CPU 可直接运行，GPU 需另装 fastembed-gpu 包，Apple Silicon 经 CoreML 运行。模型文件在首次初始化时下载。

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

- 五类嵌入/重排接口：稠密、稀疏、后期交互文本与多模态、图像、交叉编码重排
- 基于 ONNX Runtime，无需 GPU 与 GB 级 PyTorch 依赖，适用于 AWS Lambda 等 serverless 运行时
- 模型缓存目录可配置，支持 local_files_only 离线加载
- 支持接入清单外自定义模型源

## 适用场景

- 为检索增强生成（RAG）流水线批量生成文档与查询向量
- 在无 GPU 的 serverless 环境中运行嵌入生成
- 为 Qdrant 等向量数据库生成检索用嵌入
- 需要 SPLADE 稀疏检索或 ColBERT 后期交互检索时调用相应模型

## 场景标签

 · 领域:AI 基础库/嵌入与检索

## 证据(README 行号)

> L3: FastEmbed is a lightweight, fast, Python library built for embedding generation. We support popular text models. Ple
> L5: The default text embedding (`TextEmbedding`) model is Flag Embedding, presented in the MTEB leaderboard. It supports
> L9: 1. Light: FastEmbed is a lightweight library with few external dependencies. We don't require a GPU and don't downlo

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/fastembed 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3305 --> 3410
    line [3313, 3314, 3315, 3317, 3322, 3325, 3326, 3329, 3330, 3332, 3334, 3345, 3376, 3389, 3390, 3389, 3391, 3392, 3393, 3394, 3396, 3398, 3400, 3402]
```

2026-11-27 3,313 → 2026-12-26 3,402（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `cbf76b0780bd` · [字段定义](../../DATASET.md)*
