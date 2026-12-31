# Danielz-z/LGF-EEG-Emotion

⭐ 25 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Danielz-z/LGF-EEG-Emotion) · 组织维护 · 中文 README

**面向科研的跨被试 EEG 情绪识别 PyTorch 实现**

基于 PyTorch 的局部-全局特征融合框架，用于跨被试（subject-independent）EEG 情绪识别，严格遵循 LOSO 评估协议。融合三类特征：通道级 EEG 局部表征（如差分熵）、基于图的连接性全局特征、多重分形辅助特征，采用 transformer 架构进行异构模态融合。提供从特征提取、模型训练到评估的完整流水线，含 LOSO 基线模型对比与混淆矩阵指标计算。仓库不含原始数据、特征、标签或预训练模型，需自行获取并预处理数据集（如 SEED-VII）。论文发表于 IEEE EMBC 2026（oral）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 局部-全局特征融合：通道级 EEG、图连接性、多重分形三类特征
- 严格遵循 LOSO 协议的跨被试评估
- transformer 架构融合异构模态
- 完整 PyTorch 流水线：特征提取→训练→评估，含基线对比

## 适用场景

- 复现跨被试 EEG 情绪识别的 LOSO 实验结果
- 在 SEED-VII 等多被试 EEG 数据集上训练对比基线模型
- 作为局部-全局特征融合架构的科研参考实现

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: **LGF-EEG-Emotion** is a PyTorch implementation of a **local–global feature fusion framework**
> L6: for **subject-independent EEG emotion recognition** under the **Leave-One-Subject-Out (LOSO)**
> L19: A transformer-based architecture is adopted to effectively fuse heterogeneous modalities

## 星数曲线

```mermaid
xychart-beta
    title "Danielz-z/LGF-EEG-Emotion 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-31"]
    y-axis "stars" 24 --> 28
    line [27, 25, 25]
```

2026-12-01 27 → 2026-12-31 25（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bf3deff9b702` · [字段定义](../../DATASET.md)*
