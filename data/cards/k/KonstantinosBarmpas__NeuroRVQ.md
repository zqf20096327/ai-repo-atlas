# KonstantinosBarmpas/NeuroRVQ

⭐ 66 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/KonstantinosBarmpas/NeuroRVQ) · [官网](https://neurorvq.github.io) · 组织维护

**生物信号分词器与基础模型实现，面向 BCI 科研**

NeurIPS 2026 论文 NeuroRVQ 的官方实现：一套模态自适应的生物信号 tokenizer 家族（EEG/EMG/ECG/PPG），通过多尺度时间卷积分解频率成分并用分层 RVQ 码本离散化，配合相位感知训练损失做高保真重建；基于 tokenizer 训练掩码 token 预测的 NeuroRVQ-FM 基础模型，表征迁移到下游 BCI 分类任务。提供 conda 环境搭建、requirements 安装、HuggingFace 模型下载与 EEG/EMG/ECG/PPG 的加载示例代码。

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

- 提供 EEG/EMG/ECG/PPG 四种模态的 tokenizer 及预训练权重
- 多尺度时间卷积 + 分层 RVQ 码本 + 相位感知损失的分词机制
- 提供 tokenizer 重建示例与基础模型加载脚本
- 给出 EEG 五任务、ECG PTB-XL、EMG 四任务的基准结果表

## 适用场景

- 加载预训练 tokenizer 对 EEG/ECG/EMG/PPG 信号做分词与重建
- 在自己的 BCI 分类任务上微调或评测基础模型表征
- 复现论文的下游性能基准

## 场景标签

`模型评测` `科研工具` `微调` · 领域:评测与运维

## 证据(README 行号)

> L17: This is the official implementation of **NeuroRVQ**, a foundation model for biosignals powered by a state-of-the-ar
> L25: Biosignals such as electroencephalography (EEG), electrocardiography (ECG), and electromyography (EMG) encode physi
> L29: **NeuroRVQ Foundation Model** operates on the tokenized representation, using masked-token prediction with symmetri

## 星数曲线

```mermaid
xychart-beta
    title "KonstantinosBarmpas/NeuroRVQ 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 57 --> 67
    line [58, 59, 61, 62, 63, 64, 65, 66, 66]
```

2026-11-27 58 → 2026-12-26 66（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e2214df7e801` · [字段定义](../../DATASET.md)*
