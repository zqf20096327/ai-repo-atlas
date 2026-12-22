# 1113800942/ComfyUI-H3MD-Character-Sheet-Designer

⭐ 18 · Python · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/1113800942/ComfyUI-H3MD-Character-Sheet-Designer) · [官网](https://huggingface.co/yj0942/H3MD-Character-Sheet-Designer) · 个人维护 · 中文 README

**ComfyUI 角色设定图画板：从一张参考图生成多视角角色表**

以 ComfyUI 自定义节点面板形式运行的角色设定图（character sheet）生成工具：用户在图形面板中选择 8 种版式（单张肖像、Hero+4、Head 2×2、Turnaround、表情、特写等），放入面部/服装/背景图片后一键运行。机制上以全身图为基准，其余视角、姿势、表情从基准图改绘，并经 DWPose 骨架测量裁切保持人物高度一致；支持单格重绘、4K 放大与 H3 RefMod 导出。基于 Qwen Image 2.1 模型，模型权重与多个依赖节点需另行安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 8 种版式面板，一次运行生成整张设定图
- 全身基准图机制：所有视角从同一基准改绘，保持服装/背景一致
- DWPose 骨架测量裁切 + 4K 放大（VOSR2/SeedVR2）
- 内置姿势库与服装库，支持 LivePortrait 表情微调

## 适用场景

- 为漫画/动画角色生成多视角设定图
- 给游戏角色制作表情与特写参考表
- 批量生成不同服装造型的同角色视图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Character reference sheets with **Qwen Image 2.1**, made in one point-and-click panel inside ComfyUI: pick a layout,
> L29: - **Eight layouts**: Single portrait, Hero + 4, Head 2×2, Full body 2×2, Turnaround, Expressions 2×3, Closeups 2×2,

## 星数曲线

```mermaid
xychart-beta
    title "1113800942/ComfyUI-H3MD-Character-Sheet-Designer 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 10 --> 19
    line [11, 13, 15, 16, 17, 18, 18]
```

2026-12-09 11 → 2026-12-22 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1088f066e83b` · [字段定义](../../DATASET.md)*
