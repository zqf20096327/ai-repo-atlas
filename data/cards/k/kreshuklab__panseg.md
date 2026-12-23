# kreshuklab/panseg

⭐ 141 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/kreshuklab/panseg) · [官网](https://kreshuklab.github.io/panseg/latest/) · 组织维护

**3D 显微图像中密集细胞实例分割工具**

PanSeg 是面向密集排布三维体数据的细胞实例感知分割工具，流程采用两阶段策略：先用神经网络分割，再执行实例分割。针对共聚焦与光片显微镜获取的植物细胞组织调优，并随附预训练模型。安装方式为图形安装包（自带 python 与 conda），开发者可克隆仓库用 conda 环境文件安装；仓库含源码、文档、示例、测试、复现评估脚本与 conda 打包配置。项目前身为 2020 年的 PlantSeg，2.0 起更名以覆盖动植物细胞。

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

- 两阶段分割流程：神经网络 + 实例分割
- 提供预训练模型
- 提供带 python 与 conda 的安装包，开发者可用 conda 环境文件安装
- evaluation 目录含复现 Wolny et al. 定量评估的脚本

## 适用场景

- 对共聚焦/光片显微镜获取的植物组织三维图像做细胞实例分割
- 对动物细胞密集排布的三维体数据做分割
- 复现论文中的定量分割评估结果

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L16: PanSeg is a tool for cell instance aware segmentation in densely packed 3D volumetric images.
> L17: The pipeline uses a two stages segmentation strategy (Neural Network + Segmentation).
> L18: The pipeline is tuned for plant cell tissue acquired with confocal and light sheet microscopy.

## 星数曲线

```mermaid
xychart-beta
    title "kreshuklab/panseg 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-03", "2026-12-23"]
    y-axis "stars" 138 --> 142
    line [139, 140, 141, 141]
```

2026-11-24 139 → 2026-12-23 141（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bb58fce7b0aa` · [字段定义](../../DATASET.md)*
