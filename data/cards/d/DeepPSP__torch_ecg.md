# DeepPSP/torch_ecg

⭐ 275 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/DeepPSP/torch_ecg) · 个人维护

**面向心电研究者的 PyTorch 深度学习 ECG 模型框架**

用 PyTorch 实现的心电（ECG）深度学习框架，覆盖数据增强（8 种 augmenters）、预处理（去趋势/归一化/带通/重采样）、15+ 个 PhysioNet/CPSC 等数据库的读取类、CRNN/U-Net/RR-LSTM 网络与多种 CNN backbone、日志/指标/训练器组件。面向科研与开发者，用于构建分类、序列标记（QRS 检测）、波形轮廓等 ECG 下游任务模型，并附 CPSC/CinC 系列基准示例。要求 Python 3.6+，通过 pip 或源码安装；文档尚在开发中，作者声明测试流程待完善。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 15+ 个 PhysioNet/CPSC/NSRR ECG 数据库读取类，部分已测试
- 内置 CRNN、U-Net、RR-LSTM 及 VGG/ResNet/DenseNet/Xception 等 backbone
- 可配置自定义 CNN backbone（普通/可分离/抗混叠卷积切换）
- 基准基准重写为用法示例并提供训练 CLI

## 适用场景

- 训练 12 导联 ECG 心律失常分类模型
- 复现 CinC/CPSC 系列竞赛基准
- 读取与统计 PhysioNet ECG 数据库并构建 torch Dataset
- 开发 QRS 波检测或波形轮廓标注任务

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: ECG Deep Learning Framework Implemented using PyTorch.
> L150: 1. CRNN, both for classification and sequence tagging (segmentation)

## 星数曲线

```mermaid
xychart-beta
    title "DeepPSP/torch_ecg 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-03", "2026-12-05"]
    y-axis "stars" 272 --> 276
    line [275, 273, 274, 275, 275]
```

2026-11-02 275 → 2026-12-05 275（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `870f427e1859` · [字段定义](../../DATASET.md)*
