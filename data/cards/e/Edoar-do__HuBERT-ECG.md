# Edoar-do/HuBERT-ECG

⭐ 85 · Shell · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/Edoar-do/HuBERT-ECG) · 组织维护

**为心血管研究提供自监督 ECG 基础模型及训练微调工具**

HuBERT-ECG 是自监督预训练的心电（ECG）基础模型：在四国 910 万条 12 导联 ECG 上预训练，覆盖 21 个独立数据集、1.6k+ 诊断与预后目标的微调评估，提供 base/large 等三种规模。模型权重托管在 Hugging Face，可通过 AutoModel API 加载；仓库提供预训练、微调、评估、格式转换四个 CLI 入口，memmap 数据集加速大文件 I/O，附脚本复现训练。许可为 CC BY-NC 4.0（非商业）。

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

- 910 万条 12 导联 ECG 自监督预训练，三种模型规模
- Hugging Face 托管权重，AutoModel API 一行加载
- 四个 CLI 入口：pretrain/finetune/evaluate/convert
- memmap 数据集格式加速大规模训练 I/O

## 适用场景

- 微调基础模型做心电诊断或预后预测任务
- 复现论文中的预训练与多任务微调实验
- 在 Colab/T4 等有限算力下运行推理

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L10: The electrocardiogram (ECG) is a widely accessible tool for cardiovascular assessment, and thegrowing availability 
> L66: After installation, you'll have the `hubert_ecg` Python package and four CLI entry points:
> L7: 📢 SSL Pretrained and Finetuned Models on Hugging Face 🤗

## 星数曲线

```mermaid
xychart-beta
    title "Edoar-do/HuBERT-ECG 星数(近 4 点)"
    x-axis ["2026-11-17", "2026-12-04", "2026-12-14", "2026-12-16"]
    y-axis "stars" 82 --> 86
    line [83, 84, 85, 85]
```

2026-11-17 83 → 2026-12-16 85（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b55cf753ba1a` · [字段定义](../../DATASET.md)*
