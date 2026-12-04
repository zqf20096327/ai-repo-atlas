# lucidrains/lvsm-pytorch

⭐ 105 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/lucidrains/lvsm-pytorch) · 个人维护

**LVSM 大视角合成模型的 Pytorch 实现，面向研究复现**

Adobe Research 论文 LVSM（大视角合成模型，最小化 3D 归纳偏置）的非官方 Pytorch 实现，仅覆盖论文中的 Decoder-only 架构。提供 pip 安装与用法示例：可从图像输入构建模型，也支持从相机内参/外参（CameraWrapper）构建；附带基于 masked autoencoder 的自监督训练包装（重建图像与 plucker rays）。作者自述对视角合成领域较新，欢迎提交 issue/PR 纠错。附论文引用列表。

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

- LVSM Decoder-only 架构的 Pytorch 实现
- 支持从相机内参/外参构建模型（CameraWrapper）
- 提供 MAE 包装的自监督训练路径（图像与 plucker rays 重建）
- pip 一行安装（lvsm-pytorch）

## 适用场景

- 复现 LVSM 论文的新视角合成实验
- 基于给定相机的目标视图渲染研究
- 在其上尝试自监督视觉表征训练

## 场景标签

`图像生成` `科研工具` · 领域:内容生成

## 证据(README 行号)

> L9: Implementation of LVSM, SOTA Large View Synthesis with Minimal 3d Inductive Bias, from Adobe Research
> L11: We will focus only on the Decoder-only architecture in this repository.

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/lvsm-pytorch 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-04"]
    y-axis "stars" 104 --> 106
    line [105, 105]
```

2026-11-30 105 → 2026-12-04 105（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5e04cb8ec750` · [字段定义](../../DATASET.md)*
