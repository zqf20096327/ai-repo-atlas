# mlfoundations/open_clip

⭐ 14,338 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/mlfoundations/open_clip) · 组织维护

**给研究者的 CLIP 对比学习模型开源训练与推理实现**

OpenAI CLIP 的开源 PyTorch 实现，支持创建预训练或未训练模型、加载本地与 Hugging Face Hub 权重、零样本评测与线性探针脚本，另含 CLAP 音频-文本模型。提供预训练模型清单（LAION-2B、DataComp-1B 等训练数据），训练路径需额外安装 training 依赖并通过 open_clip_train 模块运行。要求 Python 3.9+ 与 PyTorch 2.6+；下游分类微调指向另一仓库 WiSE-FT。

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

- 提供 CLIP 系列模型的开源训练与推理实现
- 包含 CLAP 2 音频-文本模型与生成式 captioning 训练配置
- 支持从本地路径或 Hugging Face Hub 加载 checkpoint
- 附带多标签零样本评测与线性探针脚本

## 适用场景

- 对图像-文本对比模型做预训练或复现训练
- 加载预训练 CLIP 权重做零样本分类与嵌入计算
- 训练音频-文本嵌入模型（CLAP）
- 基于 webdataset 大规模数据训练多模态模型

## 场景标签

`多模态` `模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: Welcome to an open source implementation of OpenAI's CLIP (Contrastive Language-Image Pre-training). OpenCLIP also 
> L14: Using this codebase, we have trained several models on a variety of data sources and compute budgets, ranging from 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4914eabdaad0` · [字段定义](../../DATASET.md)*
