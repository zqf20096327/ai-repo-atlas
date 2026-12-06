# KonstantinosBarmpas/NeuroRVQ

⭐ 62 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/KonstantinosBarmpas/NeuroRVQ) · [官网](https://neurorvq.github.io) · 组织维护

**为科研者提供多模态生物电信号 tokenizer 与基础模型**

NeurIPS 2026 论文 NeuroRVQ 的官方实现：面向 EEG/ECG/EMG/PPG 生物电信号的 tokenizer 家族与对应基础模型（NeuroRVQ-FM）。Tokenizer 通过多尺度时间卷积将信号分解为频率特定表示，经 RVQ 码本离散化为神经 token，并采用相位感知训练损失；基础模型在 token 层做掩码预测预训练，表示可迁移至下游 BCI 分类任务。README 提供 conda/pip 安装步骤、HuggingFace 模型下载及 EEG/EMG/ECG/PPG 的 tokenizer 重构与基础模型加载示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 EEG/EMG/ECG/PPG 四种模态的预训练 tokenizer 权重
- 多尺度时间卷积 + 分层 RVQ 码本 + 相位感知损失的分词设计
- 提供掩码 token 预训练的基础模型（EEG/EMG v1.5 版本）
- README 含各模态模型加载与重构示例代码

## 适用场景

- 将生物电信号 token 化用于基础模型预训练
- 在 EEG/EMG/ECG 分类任务上做下游微调与基准对比
- 研究生物信号高保真重构与分词方法

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L17: This is the official implementation of **NeuroRVQ**, a foundation model for biosignals powered by a state-of-the-ar
> L25: Biosignals such as electroencephalography (EEG), electrocardiography (ECG), and electromyography (EMG) encode physi

## 星数曲线

```mermaid
xychart-beta
    title "KonstantinosBarmpas/NeuroRVQ 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-19", "2026-11-21", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 53 --> 63
    line [54, 56, 57, 58, 59, 61, 62, 62]
```

2026-11-06 54 → 2026-12-06 62（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5132780c30e7` · [字段定义](../../DATASET.md)*
