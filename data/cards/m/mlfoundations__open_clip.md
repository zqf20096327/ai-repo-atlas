# mlfoundations/open_clip

⭐ 14,299 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/mlfoundations/open_clip) · 组织维护

**CLIP 多模态模型的开源实现：训练与零样本推理库**

OpenAI CLIP（对比语言-图像预训练）的开源实现，以 PyTorch 库形式提供，另含语言-音频（CLAP）模型及生成式变体。提供预训练模型加载接口（create_model_and_transforms）、零样本 ImageNet 评估、多标签零shot 与 linear probe 脚本，并附完整训练流程（webdataset 数据格式、单进程/分布式训练脚本、FSDP2 与 torch.compile 支持）。要求 Python 3.9+ 与 PyTorch 2.6+；下游分类微调指向其另一仓库 WiSE-FT。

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

- 开源实现 CLIP，并包含 CLAP 语言-音频模型与生成式变体
- 提供在 LAION-400M/2B、DataComp-1B 等数据集上训练的多种预训练权重
- 支持零样本评估、linear probe、注意力可视化（Colab 示例）
- 完整训练栈：webdataset 数据、FSDP2、torch.compile、TrainingTask 封装

## 适用场景

- 加载预训练 CLIP/CLAP 模型做图文或音频-文本嵌入
- 对 ImageNet 等 38 个数据集做零样本分类评估
- 自建数据集训练对比学习多模态模型

## 场景标签

`多模态` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L12: Welcome to an open source implementation of OpenAI's CLIP (Contrastive Language-Image Pre-training). OpenCLIP also 
> L71: OpenCLIP requires Python 3.9+ and PyTorch 2.6+. Python 3.14 and 3.15 have been validated with PyTorch 2.15 for infe
> L96: We offer a simple model interface to instantiate both pre-trained and untrained models.

## 星数曲线

```mermaid
xychart-beta
    title "mlfoundations/open_clip 星数(近 24 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02"]
    y-axis "stars" 14208 --> 14307
    line [14233, 14234, 14236, 14238, 14216, 14247, 14256, 14257, 14261, 14263, 14265, 14266, 14268, 14271, 14276, 14279, 14278, 14281, 14284, 14288, 14293, 14295, 14296, 14299]
```

2026-10-30 14,233 → 2026-12-02 14,299（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `3c6701e24301` · [字段定义](../../DATASET.md)*
