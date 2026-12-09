# lucidrains/lvsm-pytorch

⭐ 105 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/lucidrains/lvsm-pytorch) · 个人维护

**LVSM 大视角合成模型的 PyTorch 复现库**

Adobe Research 论文 LVSM（Minimal 3D Inductive Bias 的大视角合成模型）的非官方 PyTorch 实现，仓库注明仅实现 Decoder-only 架构。提供基于图像输入与基于相机内参/外参两种构造方式，并支持用 MAE 包装实现图像与 plucker rays 的自监督重建训练。通过 pip 安装，以 Python 库形式提供使用示例与论文引用列表。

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

- LVSM Decoder-only 架构的 PyTorch 实现
- 支持从图像或相机内参/外参两种输入构造模型
- 提供 MAE 包装的自监督训练路径（重建图像与 plucker rays）

## 适用场景

- 研究大视角合成（novel view synthesis）时复现 LVSM 基线
- 基于输入图像或多视角相机参数生成新视角图像
- 实验基于 MAE 的自监督视觉重建训练

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: Implementation of LVSM, SOTA Large View Synthesis with Minimal 3d Inductive Bias, from Adobe Research
> L11: We will focus only on the Decoder-only architecture in this repository.

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/lvsm-pytorch 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-09"]
    y-axis "stars" 104 --> 106
    line [105, 105]
```

2026-11-30 105 → 2026-12-09 105（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `306ed4fb90b0` · [字段定义](../../DATASET.md)*
