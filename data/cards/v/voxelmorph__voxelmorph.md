# voxelmorph/voxelmorph

⭐ 2,769 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/voxelmorph/voxelmorph) · 组织维护

**给医学影像研究者提供无监督学习的图像配准库**

面向图像对齐/配准与形变建模的通用库，主分支为 PyTorch 实现（开发中，接口可能变动），稳定版需切换到 dev-tensorflow 分支。提供 pip 安装、预训练模型、训练脚本、双图配准脚本 register.py 以及基于 Dice 分数的测试脚本；支持 NIfTI/MGZ/npz 数据格式、无监督或半监督损失、diffeomorphic 形变场积分与仿射配准，附 SynthMorph、模板构建等多个教程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供预训练模型与训练/配准/测试脚本（train.py、register.py、test.py）
- 支持无监督与半监督学习，数据格式为 NIfTI/MGZ/npz
- 包含 SynthMorph 无需真实影像数据的配准训练策略
- 空间变换层支持 N 维仿射与稠密变换、线性/最近邻插值

## 适用场景

- 将受试者脑部影像配准到图谱（atlas）空间
- 用自己的医学影像数据集训练定制配准模型
- 构建无条件或条件形变模板
- 跨模态（CT-to-MRI）配准实验

## 场景标签

 · 领域:医学影像/计算机视觉

## 证据(README 行号)

> L3: **VoxelMorph** is a general purpose library for learning-based tools for alignment/registration, and more generally 
> L68: For a given image list file `/images/list.txt` and output directory `/models/output`, the following script will tra

## 星数曲线

```mermaid
xychart-beta
    title "voxelmorph/voxelmorph 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2761 --> 2770
    line [2762, 2764, 2763, 2764, 2767, 2766, 2767, 2768, 2769, 2769]
```

2026-11-25 2,762 → 2026-12-24 2,769（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6024f607cd42` · [字段定义](../../DATASET.md)*
