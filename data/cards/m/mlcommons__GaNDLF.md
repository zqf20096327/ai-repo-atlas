# mlcommons/GaNDLF

⭐ 191 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/mlcommons/GaNDLF) · [官网](https://gandlf.org) · 组织维护

**医学影像分割/回归/分类的深度学习应用框架**

基于 PyTorch 的通用深度学习框架，面向影像的分割、回归与分类任务，支持 2D/3D 数据、放射影像与数字化病理切片等多模态，内置嵌套交叉验证、HPC 并行计算、训练检查点与混合精度，数据增强依赖 TorchIO，可处理类别不平衡。声明无需写代码即可生成模型；官方声明仅限研究用途，未经 FDA 或其他机构批准用于临床。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持分割、回归、分类三类问题与 2D/3D 多维数据
- 内置嵌套交叉验证、HPC 并行计算与训练检查点
- 基于 TorchIO 的数据增强与类别不平衡处理
- 无需编写代码即可生成模型

## 适用场景

- 对放射影像或病理切片做分割与分类建模
- 医学影像研究中运行嵌套交叉验证实验
- 在 HPC 集群上并行训练深度学习模型

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L9: The **G**ener**a**lly **N**uanced **D**eep **L**earning **F**ramework for segmentation, regression and classificatio
> L21:  - Problem types (segmentation, regression, classification)

## 星数曲线

```mermaid
xychart-beta
    title "mlcommons/GaNDLF 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 190 --> 192
    line [191, 191]
```

2026-12-16 191 → 2026-12-24 191（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `8a7940dea4ba` · [字段定义](../../DATASET.md)*
