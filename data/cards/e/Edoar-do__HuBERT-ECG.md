# Edoar-do/HuBERT-ECG

⭐ 85 · Shell · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/Edoar-do/HuBERT-ECG) · 组织维护

**自监督 ECG 基础模型：面向心脏应用的预训练与微调代码及权重**

发布 HuBERT-ECG 心电基础模型的代码与权重：在 910 万条 12 导联 ECG 上自监督预训练，提供三种模型规模，通过 21 个独立数据集在诊断与预后目标上微调评估。模型权重经 HuggingFace AutoModel API 加载，提供预训练、微调、评估、格式转换四个 CLI 入口；支持 memmap 数据集加速大训练集 I/O，并附复现脚本。许可证为 CC BY-NC 4.0（非商业）。安装支持 venv/conda/Docker，实验在 A100 上进行，LARGE 规模可装入 T4 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预训练权重与微调权重在 Hugging Face 提供，支持 AutoModel API 加载
- 四个 CLI 入口：pretrain、finetune、evaluate、convert
- memmap 数据集格式加速大规模训练的 I/O
- 提供复现脚本，含从零训练与推理评估命令

## 适用场景

- 下载预训练 ECG 模型并在自有心电数据集上微调做诊断/预后任务
- 在单导联 ECG 设置下运行评估基准
- 复现论文中的预训练与多任务微调实验

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L11: The electrocardiogram (ECG) is a widely accessible tool for cardiovascular assessment, and thegrowing availability 
> L67: After installation, you'll have the `hubert_ecg` Python package and four CLI entry points:
> L22: All our models, SSL pretrained and finetuned, are accessible on Hugging Face 🤗 [(https://huggingface.co/Edoardo-Cop

## 星数曲线

```mermaid
xychart-beta
    title "Edoar-do/HuBERT-ECG 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-14", "2026-12-22"]
    y-axis "stars" 82 --> 86
    line [83, 84, 85, 85]
```

2026-11-23 83 → 2026-12-22 85（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `84c34f6ce896` · [字段定义](../../DATASET.md)*
