# lorenzozanizz/rendersynth

⭐ 29 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/lorenzozanizz/rendersynth) · [官网](https://lorenzozanizz.github.io/rendersynth/) · 个人维护

**给 CV 开发者用 Blender 无代码生成合成图像数据集**

Blender 扩展，通过程序化随机化与批量渲染生成合成图像数据集：以分布定义、管线操作（物体变换/材质/光照/相机）构建随机化流程，设置可复现种子，批量输出图像与 YOLO、COCO、COCO Keypoints、分割、深度、法线、CVAT XML、点云等标签格式，并支持在 Blender 内预览边界框与标签。面向中小规模计算机视觉项目，需 Blender 4.5.0+，部分功能（约束、节点编辑器、日志）仍在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 分布驱动随机化：预设概率分布与节点编辑器（开发中）定义场景参数变化
- 批量渲染支持可复现种子，管线配置可存为 JSON 做版本管理
- 导出 YOLO/COCO/关键点/分割/深度/法线/CVAT XML/点云等多种标签格式
- 在 Blender 内直接预览输出图像、边界框、标签与可见性统计

## 适用场景

- 为训练目标检测/分割模型生成带标注的合成图像数据集
- 通过参数扫描探索场景设计空间并保持可复现性
- 给 Blender 物体命名类别并按多物体实体统一标注

## 场景标签

 · 领域:计算机视觉/合成数据生成

## 证据(README 行号)

> L9: A Blender extension for generating synthetic datasets through procedural randomization and batch rendering. This add
> L35: - **Export Integration**: Export rendered datasets in formats compatible with computer vision frameworks (YOLO, COC
> L40: - **Many labeling formats** The extension currently supports:

## 星数曲线

```mermaid
xychart-beta
    title "lorenzozanizz/rendersynth 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-06", "2026-12-25"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-26 28 → 2026-12-25 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b90678311594` · [字段定义](../../DATASET.md)*
