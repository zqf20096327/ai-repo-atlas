# Deyht/CIANNA

⭐ 57 · C · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/Deyht/CIANNA) · 组织维护

**面向天体物理学家的通用深度学习框架，含 YOLO 式检测器**

通用深度学习框架，主要开发与使用场景为天文数据分析，通过低层 CUDA 实现全 GPU 加速。提供与 keras/pytorch 类似的高层 Python 接口，可构建和训练大型神经网络模型，内置自定义的 YOLO 风格目标检测器，用于 2D/3D 射电天文数据中的星系检测。开发团队来自巴黎天文台/LUX，由博士后研究人员维护；README 提供 Colab 兼容示例笔记本、Wiki 安装指南、API 文档与引文要求（Zenodo DOI）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自定义 YOLO 风格目标检测器，用于 2D/3D 射电天文星系检测
- 低层 CUDA 编程实现全 GPU 加速
- 高层 Python 接口，支持 SGD/ADAM/RMSprop 优化器与 U-Net 式架构
- 提供 Colab 兼容示例脚本与笔记本

## 适用场景

- 天文图像与射电数据中的源/星系检测
- 图像分类与目标检测模型训练
- 基于 DDPM 的模拟星系图像生成

## 场景标签

`目标检测` `模型训练` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L21: CIANNA is a general-purpose deep learning framework primarily developed and used for astronomical data analysis. Fu
> L45: * The stable branch (now V-1.0.1.4) received a few minor updates and can be installed with the new simplified CMake

## 星数曲线

```mermaid
xychart-beta
    title "Deyht/CIANNA 星数(近 2 点)"
    x-axis ["2026-10-28", "2026-11-30"]
    y-axis "stars" 56 --> 58
    line [57, 57]
```

2026-10-28 57 → 2026-11-30 57（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `32b68df0115f` · [字段定义](../../DATASET.md)*
