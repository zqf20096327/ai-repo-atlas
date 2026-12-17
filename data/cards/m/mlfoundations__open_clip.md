# mlfoundations/open_clip

⭐ 14,336 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/mlfoundations/open_clip) · 组织维护

**CLIP 的开源 PyTorch 实现：训练与加载图文/音频对比模型**

OpenAI CLIP 的开源实现，提供预训练与未训练模型的创建、加载、推理与训练代码；除图文 CLIP 外还包含语言-音频（CLAP）模型及生成式相关模型。用该代码库在 LAION-400M、LAION-2B、DataComp-1B 等数据集上训练了多批模型，支持零样本评估、线性探针、多标签零_shot 脚本，模型权重托管于 Hugging Face Hub。要求 Python 3.9+ 与 PyTorch 2.6+，通过 pip 安装，训练需额外 extras；下游分类微调指向独立的 WiSE-FT 仓库。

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

- 提供 create_model_and_transforms 统一接口加载预训练/未训练模型，支持本地路径与 Hugging Face 权重
- 包含 CLAP 2 可变长音频-文本模型（5 个规格）与 NaFlex 可变分辨率图像塔
- 训练栈含 FSDP2、torch.compile 策略、TrainingTask 封装与长度分桶
- 提供零样本 ImageNet 评估、多标签零样本与线性探针脚本

## 适用场景

- 加载预训练 CLIP/SigLIP 模型做图文嵌入与零样本分类
- 在自建图文数据集上用 webdataset 训练对比模型
- 用 CLAP 模型将可变长音频与文本映射到共享嵌入空间

## 场景标签

`模型训练` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L12: Welcome to an open source implementation of OpenAI's CLIP (Contrastive Language-Image Pre-training). OpenCLIP also 
> L71: OpenCLIP requires Python 3.9+ and PyTorch 2.6+. Python 3.14 and 3.15 have been validated with PyTorch 2.15 for infe
> L154: This repository is focused on training CLIP models. To fine-tune a *trained* zero-shot model on a downstream class

## 星数曲线

```mermaid
xychart-beta
    title "mlfoundations/open_clip 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 14265 --> 14342
    line [14271, 14276, 14279, 14278, 14281, 14284, 14288, 14293, 14295, 14296, 14299, 14305, 14304, 14307, 14309, 14313, 14323, 14325, 14328, 14331, 14332, 14334, 14336]
```

2026-11-18 14,271 → 2026-12-17 14,336（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `6c96233234f5` · [字段定义](../../DATASET.md)*
