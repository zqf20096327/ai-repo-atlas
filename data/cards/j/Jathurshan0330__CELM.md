# Jathurshan0330/CELM

⭐ 19 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Jathurshan0330/CELM) · [官网](https://arxiv.org/abs/2601.22197) · 组织维护

**从长程脑电记录生成临床报告的研究模型与基准**

CELM 是论文《Neural Signals Generate Clinical Notes in the Wild》的官方代码仓库：将预训练 EEG 基础模型（CBraMod）与语言模型结合，对长时程、变长脑电记录做多尺度临床报告生成（记录描述、背景活动、癫痫样异常、事件/发作、印象）。随仓库提供 9,922 份报告配约 11,000 小时脑电的基准构建管线、预训练投影权重、推理与训练脚本及单模态基线复现脚本。模型权重尚在 HuggingFace 发布中（标注 Work in Progress）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- EEG 到临床报告的多尺度端到端生成（描述/背景/异常/事件/印象）
- 提供 9,048 名患者、约 11,000 小时脑电配 9,922 份报告的基准构建管线
- 提供预训练投影权重推理、训练脚本与单模态基线复现脚本
- 支持含/不含患者病史（zero-shot）两种设定

## 适用场景

- 复现论文中的 EEG 报告生成实验与基线结果
- 构建 EEG-Report 基准数据集用于评测
- 在其架构基础上研究脑电与语言模型的多模态融合

## 场景标签

`模型评测` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L17: We therefore develop CELM, the first clinical EEG-to-Language foundation model capable of summarizing longduration,
> L18: background activity, epileptiform abnormalities, events/seizures, and impressions. Experimental results show that, 

## 星数曲线

```mermaid
xychart-beta
    title "Jathurshan0330/CELM 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-23 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a80d6c68ca78` · [字段定义](../../DATASET.md)*
