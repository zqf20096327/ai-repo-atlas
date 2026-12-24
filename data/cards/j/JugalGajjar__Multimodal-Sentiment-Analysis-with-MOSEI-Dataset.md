# JugalGajjar/Multimodal-Sentiment-Analysis-with-MOSEI-Dataset

⭐ 15 · Python · MIT · 推送 2026-05-24 · [GitHub](https://github.com/JugalGajjar/Multimodal-Sentiment-Analysis-with-MOSEI-Dataset) · 个人维护

**面向情感与情绪理解的可解释多模态融合架构**

X-MoFE 是一个多模态融合架构项目，针对情感与情绪理解任务，按样本学习应信任哪个模态、哪些跨模态交互驱动预测，并检验解释是否忠实于模型真实敏感度。当前仓库处于骨架状态，实现分阶段构建中；先期预印本代码（BERT 文本嵌入 + COVAREP 音频特征 + OpenFace 视觉特征在 CMU-MOSEI 上的 transformer 交叉注意力融合）保留在 legacy/ 目录，含处理好的特征数据。采用 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按样本学习模态信任度并输出忠实性可检验的解释
- legacy/ 保留 CMU-MOSEI 上文本/音频/视觉三模态融合的先期代码与特征数据
- 关联预印本 arXiv:2505.06110

## 适用场景

- 复现多模态情感分析实验
- 研究跨模态注意力融合与解释忠实性
- 在 CMU-MOSEI 数据集上开展情感计算研究

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: X-MoFE is an explainable multimodal fusion architecture for emotion and sentiment understanding. It learns
> L7: > **Status:** the repository skeleton is in place; implementation is being built phase by phase. The
> L12: The preliminary preprint — transformer cross-attention fusion on CMU-MOSEI with BERT-CLS text embeddings, time-aver

## 星数曲线

```mermaid
xychart-beta
    title "JugalGajjar/Multimodal-Sentiment-Analysis-with-MOSEI-Dataset 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-16 15 → 2026-12-24 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c959e5ea117e` · [字段定义](../../DATASET.md)*
