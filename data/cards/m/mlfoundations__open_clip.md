# mlfoundations/open_clip

⭐ 14,323 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/mlfoundations/open_clip) · 组织维护

**CLIP 对比图文预训练模型的开源实现与训练库**

OpenAI CLIP 的开源 PyTorch 实现，除图文对比模型外还包含语言-音频（CLAP 2）模型及生成式变体，附带在 LAION-2B、DataComp-1B 等数据集上训练的多个预训练权重。提供模型实例化接口、zero-shot 评测与线性探针脚本、训练栈（FSDP2、torch.compile 策略、长度分桶）与回归测试。要求 Python 3.9+ 与 PyTorch 2.6+，通过 PyPI 安装，训练额外安装 training 依赖组；训练脚本对下游集成有迁移注意事项。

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

- 提供多组预训练权重（LAION-2B/DataComp-1B 等）及 zero-shot 结果表
- 包含 CLAP 2 变长音频-文本模型与生成式 GenLIP/GenLAP 训练配置
- 支持变分辨率 NaFlex 图像塔与现代文本塔（RoPE/SwiGLU/RMSNorm）
- zero-shot 多标签评测与 linear probe 辅助脚本

## 适用场景

- 加载预训练 CLIP/CLAP 模型做图文或音频-文本嵌入与 zero-shot 分类
- 在大规模 webdataset 上自行训练对比语言-图像模型
- 在下游分类任务上微调零样本模型（配合 WiSE-FT）

## 场景标签

`模型训练` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: Welcome to an open source implementation of OpenAI's CLIP (Contrastive Language-Image Pre-training). OpenCLIP also 
> L71: OpenCLIP requires Python 3.9+ and PyTorch 2.6+. Python 3.14 and 3.15 have been validated with PyTorch 2.15 for infe

## 星数曲线

```mermaid
xychart-beta
    title "mlfoundations/open_clip 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 14255 --> 14329
    line [14261, 14263, 14265, 14266, 14268, 14271, 14276, 14279, 14278, 14281, 14284, 14288, 14293, 14295, 14296, 14299, 14305, 14304, 14307, 14309, 14313, 14323, 14323]
```

2026-11-12 14,261 → 2026-12-11 14,323（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `abc7c02e96ce` · [字段定义](../../DATASET.md)*
