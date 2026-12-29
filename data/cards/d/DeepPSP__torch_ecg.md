# DeepPSP/torch_ecg

⭐ 276 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/DeepPSP/torch_ecg) · 个人维护

**给心电研究者的 PyTorch 深度学习 ECG 模型框架**

基于 PyTorch 的心电信号（ECG）深度学习框架，按模块组织：数据增强器（8 种）、信号预处理器、17 个公开 ECG 数据库的读取器、神经网络架构（CRNN、序列标注网络、U-Net、RR-LSTM 等）及多种 CNN 骨干网络，另含日志器、输出容器、指标计算与抽象训练器。要求 Python 3.11+，通过 pip 安装，附带以 benchmarks 形式改写的用法示例。不含大语言模型相关内容。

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

- 17 个 PhysioNet/CPSC 等 ECG 数据库读取器并维护元数据
- 内置 CRNN、ECG_SEQ_LAB_NET、U-Net、RR-LSTM 等架构与 7 种 CNN 骨干
- 统一管理的数据增强器（mixup、cutmix 等 8 种）与预处理器
- 分类、序列标注、波形划分、R 峰检测任务的输出容器与指标类

## 适用场景

- 训练 ECG 分类或序列标注模型参加生理信号挑战赛
- 读取 PhysioNet/CPSC 公开心电数据库并构建 Dataset
- 用内置骨干网络搭建自定义 ECG 模型结构

## 场景标签

`模型训练` `科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L13: ECG Deep Learning Framework Implemented using PyTorch.
> L164: 1. CRNN, both for classification and sequence tagging (segmentation)
> L327: This is a collection of traditional (non deep learning) algorithms for R peaks detection collected from WFDB and B

## 星数曲线

```mermaid
xychart-beta
    title "DeepPSP/torch_ecg 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-27", "2026-12-29"]
    y-axis "stars" 273 --> 277
    line [274, 275, 276, 276]
```

2026-11-30 274 → 2026-12-29 276（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c57f36c5901a` · [字段定义](../../DATASET.md)*
