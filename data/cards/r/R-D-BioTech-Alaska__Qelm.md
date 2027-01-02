# R-D-BioTech-Alaska/Qelm

⭐ 28 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/R-D-BioTech-Alaska/Qelm) · [官网](https://www.Qelm.org) · 组织维护

**量子增强语言模型框架：训练与运行量子电路驱动的 NLP 模型**

围绕可训练量子电路构建的生成式语言模型框架，包含 token 嵌入、量子注意力、量子前馈层、次位编码等完整语言模型核心，以及参数-shift 梯度、SPSA、Adam 等训练路径。提供数据准备工具（本地文本与 Hugging Face 数据集）、.qelm 模型格式、Trainer GUI 和独立聊天界面。后端支持 CPU 本地态矢量模拟、Qiskit Aer 噪声选项及 IBM Quantum 真实硬件（实验性，不支持 Windows）。README 声明项目当前优先级让位于 Brain 项目，Qiskit 未来将不再是所有本地路径的必需项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 量子通道作为架构组成部分：编码、门操作、解码、后端路由
- 次位编码保留 qubit 态的幅度与相位两类特征
- 完整训练管线：logits、next-token 损失、困惑度、模型保存
- 后端覆盖 CPU 态矢量、Qiskit Aer 与 IBM Quantum 硬件（实验性）

## 适用场景

- 学习 NLP 中的量子电路构建与参数化训练
- 在本地模拟或真实量子硬件上实验量子语言模型
- 准备文本/Hugging Face 数据集并训练小型量子语言模型

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L27:  QELM is not a classical language model with a small quantum circuit attached to it.
> L28:  It is a complete language-model framework built around trainable quantum circuits, quantum channels, sub-bit encod

## 星数曲线

```mermaid
xychart-beta
    title "R-D-BioTech-Alaska/Qelm 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-13", "2027-01-02"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-04 27 → 2027-01-02 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `697155a749ad` · [字段定义](../../DATASET.md)*
