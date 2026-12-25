# mlfoundations/open_clip

⭐ 14,344 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/mlfoundations/open_clip) · 组织维护

**给 CV/多模态研究者的 CLIP 类对比学习模型开源实现与训练库**

OpenAI CLIP 的开源 PyTorch 实现，除图像-文本对比模型外还包含语言-音频（CLAP 2）模型与生成式模型。用该代码库在 LAION-400M、LAION-2B、DataComp-1B 等数据集上训练了多种规模模型，提供预训练权重加载、零样本评估、线性探针脚本，以及从单进程到 FSDP2 的训练栈。需要 Python 3.9+ 与 PyTorch 2.6+，pip 安装；训练另有 extras 依赖。微调已训练模型需转用其 WiSE-FT 仓库。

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

- CLIP 类对比模型的 PyTorch 开源实现，含训练与推理代码
- 提供多组预训练权重（LAION/DataComp/DFN/SigLIP/MetaCLIP 等）与零样本评估
- 4.x 新增 CLAP 2 变长音频-文本模型与 NaFlex 变分辨率图像塔
- 零样本多标签评估与线性探针的辅助脚本

## 适用场景

- 加载预训练 CLIP 模型做零样本图像分类
- 在自己的图文/音频-文本数据上训练对比学习模型
- 计算图像与文本嵌入用于检索下游系统
- 复现对比学习 scaling laws 相关研究

## 场景标签

`多模态` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L12: Welcome to an open source implementation of OpenAI's CLIP (Contrastive Language-Image Pre-training). OpenCLIP also 
> L14: Using this codebase, we have trained several models on a variety of data sources and compute budgets, ranging from 
> L71: OpenCLIP requires Python 3.9+ and PyTorch 2.6+. Python 3.14 and 3.15 have been validated with PyTorch 2.15 for infe

## 星数曲线

```mermaid
xychart-beta
    title "mlfoundations/open_clip 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14283 --> 14349
    line [14288, 14293, 14295, 14296, 14299, 14305, 14304, 14307, 14309, 14313, 14323, 14325, 14328, 14331, 14332, 14334, 14336, 14338, 14340, 14339, 14340, 14338, 14342, 14343, 14344]
```

2026-11-26 14,288 → 2026-12-25 14,344（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a5cc4852711c` · [字段定义](../../DATASET.md)*
