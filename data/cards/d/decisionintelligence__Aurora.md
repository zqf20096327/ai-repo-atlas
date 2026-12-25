# decisionintelligence/Aurora

⭐ 87 · Python · 推送 2026-12-24 · [GitHub](https://github.com/decisionintelligence/Aurora) · [官网](https://arxiv.org/pdf/2509.22295) · 组织维护 · 中文 README

**科研人员的时间序列基础模型：零样本生成式概率预测**

ICLR 2026 论文的官方代码仓库，提供多模态时间序列基础模型 Aurora。模型采用 Modality-Guided Multi-head Self-Attention 与 Prototype-Guided Flow Matching，跨模态预训练注入领域知识，输出生成式概率预测。已发布至 PyPI，pip 一行安装后即可零样本预测；仓库同时提供原始代码与 Hugging Face 预训练检查点，支持用户在自己的时间序列语料上预训练，并附 5 个基准的复现脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 零样本生成式概率时间序列预测
- 多模态编码与流匹配解码的两阶段架构
- PyPI 一行安装（aurora-model==0.2.1）
- 提供 5 个基准（TimeMMD/TSFM-Bench/ProbTS/TFB/EPF）复现脚本与自建语料预训练支持

## 适用场景

- 对新领域时间序列做零样本概率预测
- 融合文本等多模态信息提升预测效果
- 在自己的时间序列语料上预训练基础模型
- 在学术基准上复现论文实验结果

## 场景标签

`多模态` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L9: Aurora is a highly capable multimodal time series foundation model. Based on the **Modality-Guided Multi-head Self-A
> L32: Then you can use the Aurora model to make zero-shot probabilistic forecasting!
> L54: We release the original code of Aurora in this repo. You can also download the pretrained checkpoints in our huggin

## 星数曲线

```mermaid
xychart-beta
    title "decisionintelligence/Aurora 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 79 --> 88
    line [81, 80, 82, 83, 85, 86, 87, 87]
```

2026-11-26 81 → 2026-12-25 87（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `aba678bdc8da` · [字段定义](../../DATASET.md)*
