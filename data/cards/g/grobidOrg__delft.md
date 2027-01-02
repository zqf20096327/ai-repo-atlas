# grobidOrg/delft

⭐ 419 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/grobidOrg/delft) · 组织维护

**文本深度学习框架：序列标注与文本分类任务**

基于 Keras 和 TensorFlow 的文本处理框架，覆盖序列标注（命名实体标注、信息抽取）与文本分类两类任务，复现多种标准深度学习架构并提供统一 API 与输入格式。特色机制包括：富文本支持（PDF/HTML 中带版式信息的 token）、去嵌入的轻量化 RNN 模型（多数模型小于 2MB）、动态数据生成器避免数据全量驻留内存、HuggingFace transformers 集成为 Keras 层、含 n 折交叉验证的评估框架。通过 JEP 在 GROBID 中有原生 Java 集成。GPU 用于训练；0.4.x 要求 Python 3.10+、TensorFlow 2.17 与 CUDA 12.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 覆盖序列标注与文本分类的多种架构（RNN 与 transformers）
- 去嵌入 RNN 模型压缩（如 toxic comment 分类器从 230MB 降至 1.8MB）
- HuggingFace transformers 集成为 Keras 层
- 支持多 GPU 训练与推理，含 SLURM 分布式训练脚本

## 适用场景

- 在文档级富文本上做命名实体标注与信息抽取
- 复现和对比 NLP 基准模型结果
- 对评论类文本做分类模型训练与评估

## 场景标签

 · 领域:NLP/机器学习框架

## 证据(README 行号)

> L10: __DeLFT__ (**De**ep **L**earning **F**ramework for **T**ext) is a Keras and TensorFlow framework for text processin
> L16: 2. __Reproducibility and benchmarking__: by implementing several references/state-of-the-art models for both sequen
> L38: The DeLFT __0.4.x__ release line has been tested successfully with Python 3.10/3.11 and TensorFlow 2.17 (see the Py

## 星数曲线

```mermaid
xychart-beta
    title "grobidOrg/delft 星数(近 2 点)"
    x-axis ["2026-12-25", "2027-01-02"]
    y-axis "stars" 418 --> 420
    line [419, 419]
```

2026-12-25 419 → 2027-01-02 419（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `408f36087be9` · [字段定义](../../DATASET.md)*
