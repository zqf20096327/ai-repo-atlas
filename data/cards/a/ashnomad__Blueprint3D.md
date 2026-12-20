# ashnomad/Blueprint3D

⭐ 10 · Python · 推送 2026-01-11 · [GitHub](https://github.com/ashnomad/Blueprint3D) · 个人维护

**将 2D 户型图转换为 3D 建筑模型的深度学习管线**

由三个模块组成的图像到 3D 管线：SplitFloor 检测墙体、门、窗等结构元素，SemaFloor 检测房间边界与可居住区域，ForgeFloor 调度神经网络、用形态学操作清理掩膜并将 2D 数据拉伸为 3D 网格。输入为 JPG/PNG 户型图，输出 OBJ 模型、可视化叠加图与分割 CSV。提供 GUI（实时预览）与 CLI 两种运行方式，需 Python 3.8+，建议配备 CUDA GPU 用于训练与快速推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个深度学习模块分别检测结构元素与房间区域
- 形态学处理与 3D 拉伸生成 OBJ 模型
- 提供 GUI 与 CLI 两种运行方式
- 输出包含 3D 网格、叠加可视化与分割 CSV

## 适用场景

- 把扫描或拍摄的户型图转成可交互的 3D 模型
- 批量处理户型图片生成墙体与房间结构
- 查看房间分割结果的结构化 CSV 数据

## 场景标签

`图像视频处理` `目标检测` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: This project is a comprehensive solution for converting 2D floor plan images into interactive 3D models. It utilizes
> L29: 1. **SplitFloor**: A deep learning module responsible for detecting structural elements (Walls, Doors, Windows).
> L31: 3. **ForgeFloor**: The core pipeline that orchestrates the neural networks, processes the geometric data, and extru

## 星数曲线

```mermaid
xychart-beta
    title "ashnomad/Blueprint3D 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `bd7dad435e39` · [字段定义](../../DATASET.md)*
