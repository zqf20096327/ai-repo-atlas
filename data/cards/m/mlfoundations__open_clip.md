# mlfoundations/open_clip

⭐ 14,348 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/mlfoundations/open_clip) · 组织维护

**CLIP 对比语言-图像预训练的开源实现与预训练模型库**

OpenAI CLIP 的开源实现，用 PyTorch 提供预训练与未训练模型的实例化接口、加载（本地路径与 Hugging Face checkpoint）、零样本评估与线性探测脚本，并包含 CLAP 2 音频-文本模型与生成式 GenLIP/GenLAP 训练配置。仓库本身可用于训练 CLIP 模型，提供 webdataset 格式数据准备说明与多进程训练脚本；下游分类任务的微调被引导至独立的 WiSE-FT 仓库。要求 Python 3.9+ 与 PyTorch 2.6+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 17.7 天,年发版 1,65 位贡献者
- 涨星:近 1 天 **+4**(自 20261016 起算)
- 安装:pypi 包 `open_clip_torch` 月下载无数据

## 能力要点

- 提供预训练模型接口 create_model_and_transforms，支持本地路径与 Hugging Face checkpoint 加载
- 训练过 LAION-400M/2B、DataComp-1B 等数据集上的多组模型并给出零样本 ImageNet 精度表
- 包含 CLAP 2 音频-文本模型（5 个规模）与多标签零样本评估、线性探测脚本
- 提供 pip 训练扩展（open_clip_torch[training]）与 FSDP2、torch.compile 等训练栈

## 适用场景

- 加载预训练 CLIP 模型做图像-文本嵌入与零样本分类
- 在自建图文数据集上从头或继续训练对比学习模型
- 将音频与文本映射到共享嵌入空间（CLAP 2）

## 场景标签

`模型训练` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L12: Welcome to an open source implementation of OpenAI's CLIP (Contrastive Language-Image Pre-training). OpenCLIP also 
> L96: We offer a simple model interface to instantiate both pre-trained and untrained models.
> L154: This repository is focused on training CLIP models. To fine-tune a *trained* zero-shot model on a downstream class

## 星数曲线

```mermaid
xychart-beta
    title "mlfoundations/open_clip 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14300 --> 14352
    line [14305, 14304, 14307, 14309, 14313, 14323, 14325, 14328, 14331, 14332, 14334, 14336, 14338, 14340, 14339, 14340, 14338, 14342, 14343, 14344, 14345, 14347, 14348, 14348]
```

2026-12-03 14,305 → 2027-01-02 14,348（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6af90e27a053` · [字段定义](../../DATASET.md)*
