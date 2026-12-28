# zmyybc/AlphaNet

⭐ 123 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/zmyybc/AlphaNet) · 组织维护

**面向原子体系模拟的等变局域坐标架机器学习势模型**

基于局域坐标架的等变神经网络原子间势，通过等变局域坐标架与可学习坐标架变换利用原子环境的局域几何结构，并以矩阵积态收缩实现多体消息传递。基于 PyTorch Lightning 提供 alpha-train/alpha-conv/alpha-eval 命令行训练、转换与评估流程，另提供 JAX 实现与 torch→flax→haiku 检查点转换脚本、ASE calculator、deepmd/extxyz 数据集转换脚本，以及覆盖材料与催化场景的多个预训练模型。在 LAMMPS 中使用需切换到 lammps 分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 PyTorch Lightning 的命令行训练/评估/检查点转换流程（alpha-train 等）
- 提供 JAX 版实现与 torch→flax→haiku 检查点转换脚本
- 发布多个预训练模型（MPtrj/OMAT24/MATPES-r2scan/AQCAT25 等）
- 提供 ASE calculator 并支持 ZBL 势与非周期边界条件

## 适用场景

- 训练用于材料能量/力/应力预测的机器学习势
- 在 LAMMPS 分支中部署机器学习势做原子模拟
- 使用预训练模型对材料表面吸附与催化反应体系做推理
- 将自训练的 torch 检查点转换为 JAX 版以加速推理

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: We present **AlphaNet**, a local frame-based equivariant model designed to tackle the challenges of achieving both a
> L120: Our code is based on pytorch-lightning, and in this version we provide command line interaction, which makes Alpha
> L216: - AlphaNet-MPtrj-v1: A model trained on the MpTrj dataset.

## 星数曲线

```mermaid
xychart-beta
    title "zmyybc/AlphaNet 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-26", "2026-12-28"]
    y-axis "stars" 121 --> 124
    line [122, 123, 123]
```

2026-11-29 122 → 2026-12-28 123（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `681b88baf32b` · [字段定义](../../DATASET.md)*
