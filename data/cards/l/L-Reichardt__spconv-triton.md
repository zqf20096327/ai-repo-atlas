# L-Reichardt/spconv-triton

⭐ 10 · Python · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/L-Reichardt/spconv-triton) · 个人维护

**跨 GPU 厂商的 PyTorch 稀疏卷积库，替代 spconv 2.x**

用 Triton 重写的 PyTorch 稀疏卷积库，覆盖 1D–4D 子流形卷积、常规稀疏卷积、转置/逆卷积与池化，同一份代码可在 NVIDIA、AMD 及其他支持 Triton 的加速器上运行。定位为 spconv 2.x 的 drop-in 替代，仅需更换 import 即可沿用现有模型、checkpoint 与训练循环（OpenPCDet、mmdetection3d 等）。与 spconv 2.3.8 数值对齐（冻结黄金数据测试）；不支持 CPU-only，NMS 等 box 操作未移植。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整算子集：SubM 卷积、Conv3D、转置/逆卷积、池化（1D–4D）
- 单次 import 替换即可迁移 spconv 模型与 checkpoint，无需重训
- 同一 Triton 代码运行于 NVIDIA 与 AMD（ROCm）硬件
- 以冻结黄金数据测试套件验证与 spconv 2.3.8 的数值一致性

## 适用场景

- 在 AMD 或非 NVIDIA 加速器上运行 LiDAR 3D 检测/分割模型
- 在较新版本的 PyTorch/Python 环境中继续使用 spconv 风格网络
- 迁移 OpenPCDet 或 mmdetection3d 中已训练的 spconv checkpoint

## 场景标签

 · 领域:深度学习/3D 点云感知

## 证据(README 行号)

> L5: Hardware-agnostic sparse convolution for PyTorch. Submanifold and regular sparse convolution in 1D to 4D, transposed
> L7: spconv-Triton is a drop-in replacement for spconv 2.x, the sparse convolution backbone behind LiDAR 3D object detect

## 星数曲线

```mermaid
xychart-beta
    title "L-Reichardt/spconv-triton 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-05 10 → 2026-12-06 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `301a61c5900b` · [字段定义](../../DATASET.md)*
