# GET-Foundation/get_model

⭐ 118 · Jupyter Notebook · 推送 2026-12-23 · [GitHub](https://github.com/GET-Foundation/get_model) · 组织维护

**跨细胞类型转录调控多模态基础模型框架，供科研训练与推理**

GET（General Expression Transformer）是人类细胞类型转录调控基础模型的官方实现，采用 transformer 架构（Region Embedding、Transformer Encoder、任务头），支持表达预测、Motif→ATAC 预测、微调与解释等任务。以 Python 包 get_model 与分析接口 gcell 提供，用 Hydra 管理 YAML 配置与命令行实验；提供 pip、conda/mamba、Docker/Singularity 三种安装途径，预训练数据与 checkpoint 存于 AWS S3（Requester Pays）。许可为 CC BY-NC 4.0，商用需联系作者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- transformer 架构基础模型，支持表达与 ATAC 预测等任务头
- Hydra YAML 分层配置与命令行训练/微调接口
- 提供 Docker/Singularity 镜像与 Jupyter notebook 运行方式
- 预训练数据、教程数据与 checkpoint 位于 AWS S3（Requester Pays）

## 适用场景

- 在自有 scATAC/scRNA 数据上微调转录调控模型
- 运行 Motif→ATAC 预测与模型解释分析
- 用于跨细胞类型转录调控的因果发现研究

## 场景标签

`科研工具` `微调` · 领域:学习与行业

## 证据(README 行号)

> L9: A foundation model of transcription across human cell types.
> L126: GET uses a transformer-based architecture with several key components:
> L168: A foundation model of transcription across human cell types. Nature (2024). https://doi.org/10.1038/s41586-024-083

## 星数曲线

```mermaid
xychart-beta
    title "GET-Foundation/get_model 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-12", "2026-12-24"]
    y-axis "stars" 114 --> 119
    line [115, 116, 117, 118, 118]
```

2026-11-25 115 → 2026-12-24 118（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2334a438b3ff` · [字段定义](../../DATASET.md)*
