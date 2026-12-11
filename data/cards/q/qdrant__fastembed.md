# qdrant/fastembed

⭐ 3,330 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/qdrant/fastembed) · [官网](https://qdrant.github.io/fastembed/) · 组织维护

**轻量 Python 嵌入生成库：文本/图像转向量与重排**

基于 ONNX Runtime 的嵌入生成 Python 库，不依赖 GPU 与 PyTorch 大体积依赖。提供密集文本嵌入（默认 Flag Embedding）、稀疏嵌入（SPLADE++）、后期交互模型（ColBERT/ColPali）、图像嵌入及交叉编码重排器，支持自定义接入列表外模型。模型首次初始化时下载并缓存，支持离线加载、线程数与并行参数配置；GPU 需另装 fastembed-gpu 包，Apple Silicon 通过 CoreML 运行。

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

- 密集/稀疏/后期交互文本嵌入与图像嵌入、多模态嵌入
- 交叉编码重排器（TextCrossEncoder）
- 基于 ONNX Runtime，无需 GPU 与 PyTorch 依赖
- 模型缓存目录可配置，支持 local_files_only 离线加载

## 适用场景

- 为检索与 RAG 系统批量生成文本向量
- 在 AWS Lambda 等无 GPU 的 serverless 环境生成嵌入
- 检索流程中加入交叉编码重排
- 文档图像的多模态嵌入（ColPali）

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: FastEmbed is a lightweight, fast, Python library built for embedding generation. We support popular text models. Ple
> L9: 1. Light: FastEmbed is a lightweight library with few external dependencies. We don't require a GPU and don't downlo

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/fastembed 星数(近 17 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3291 --> 3333
    line [3294, 3299, 3300, 3302, 3306, 3307, 3308, 3313, 3314, 3315, 3317, 3322, 3325, 3326, 3329, 3330, 3330]
```

2026-11-12 3,294 → 2026-12-11 3,330（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e372c2b848e4` · [字段定义](../../DATASET.md)*
