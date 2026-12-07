# mlfoundations/open_clip

⭐ 14,309 · Python · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/mlfoundations/open_clip) · 组织维护

**CLIP 对比学习模型的开源 PyTorch 实现，供训练与零样本推理**

OpenAI CLIP（对比语言-图像预训练）的开源 PyTorch 实现，另包含 CLAP 语言-音频模型与相关生成模型。提供预训练模型实例化接口（create_model_and_transforms、list_pretrained），支持加载本地路径与 Hugging Face Hub 权重，内置零样本评估、多标签零样本与线性探针辅助脚本，以及多进程训练栈（webdataset 数据、FSDP2、torch.compile）。要求 Python 3.9+ 与 PyTorch 2.6+；下游分类微调指向另一仓库 WiSE-FT。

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

- 提供 CLIP/CLAP 等预训练模型的加载与零样本推理接口
- 支持 LAION-2B、DataComp-1B 等数据源训练的多组预训练权重
- 训练栈支持 webdataset、FSDP2、torch.compile 与长度分桶
- 可选 audio 依赖组（open_clip_torch[audio]）支持旧 CLAP 模型

## 适用场景

- 用预训练 CLIP 模型做图像-文本嵌入与零样本分类
- 在自建图文对数据上训练对比学习模型
- 加载本地或 Hugging Face 上的 open_clip 权重做推理
- 用 CLAP 模型计算音频-文本共享嵌入

## 场景标签

`模型训练` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L12: Welcome to an open source implementation of OpenAI's CLIP (Contrastive Language-Image Pre-training). OpenCLIP also 
> L18: Experimental helper scripts for multilabel zero-shot evaluation (`scripts/multilabel_zeroshot.py`) and linear probe
> L71: OpenCLIP requires Python 3.9+ and PyTorch 2.6+. Python 3.14 and 3.15 have been validated with PyTorch 2.15 for infe

## 星数曲线

```mermaid
xychart-beta
    title "mlfoundations/open_clip 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 14207 --> 14318
    line [14216, 14247, 14256, 14257, 14261, 14263, 14265, 14266, 14268, 14271, 14276, 14279, 14278, 14281, 14284, 14288, 14293, 14295, 14296, 14299, 14305, 14304, 14307, 14309, 14309]
```

2026-11-07 14,216 → 2026-12-07 14,309（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `38ae9a76e451` · [字段定义](../../DATASET.md)*
