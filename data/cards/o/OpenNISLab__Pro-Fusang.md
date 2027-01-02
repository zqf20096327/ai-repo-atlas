# OpenNISLab/Pro-Fusang

⭐ 20 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/OpenNISLab/Pro-Fusang) · 组织维护 · 中文 README

**论文复现代码：单台毫米波雷达的物体识别系统 Fusang**

Mobisys 2023 论文 Fusang 的开源实现：使用一台商用毫米波雷达（Ti-IWR1843）的 HRRP 与 IQ 回波数据，经 SVMD 去多径噪声、提取 Leaves/Branches 两种图结构特征，分别用 GCN 与 LSTM 分类后融合输出识别结果，实验覆盖 24 类室内物体。流程依赖 Windows 10 与 Matlab R2021b+，训练约 5 小时（GPU）；作者声明代码为研究原型，复杂真实场景中可能存在问题，且用于新数据集需重新训练阈值参数。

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

- 单台商用 mmWave 雷达（Ti-IWR1843）采集数据，无需光学硬件
- HRRP 与 IQ 域两种图结构特征 + GCN/LSTM 融合分类
- 公开 94.5GB 原始与预处理数据集（00_Fusang_dataset）供复现
- 识别流程含预处理、特征提取、训练、测试四步逐步指令

## 适用场景

- 复现论文中 24 类物体的毫米波雷达识别实验
- 基于公开数据集研究图神经网络在雷达信号上的应用
- 在自己的雷达采集数据上训练物体识别模型（需重调阈值）

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: >Fusang is a novel object recognition system that only requires a single COTS mmWave Radar. It uses HRRP data and IQ
> L11: >The basic idea of Fusang is leveraging the large bandwidth of mmWave Radars to capture a unique set of fine-graine
> L104: #### 3.3 Training model

## 星数曲线

```mermaid
xychart-beta
    title "OpenNISLab/Pro-Fusang 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-02"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-27 20 → 2027-01-02 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3406a0111b1a` · [字段定义](../../DATASET.md)*
