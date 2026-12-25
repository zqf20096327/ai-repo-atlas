# AEmotionStudio/ComfyUI-MagnifyGlass

⭐ 25 · TypeScript · GPL-3.0 · 推送 2026-11-04 · [GitHub](https://github.com/AEmotionStudio/ComfyUI-MagnifyGlass) · [官网](https://aemotionstudio.org/) · 组织维护

**给 ComfyUI 画布提供可配置放大镜与节点检查面板**

作为 ComfyUI 的自定义节点扩展，在画布上提供放大镜视图（最高 10 倍缩放、尺寸/边框/形状可配置、WebGL 渲染）、Inspector 节点检查面板（实时显示并编辑所悬停节点的各 widget、按执行顺序导航）、可脱离主窗口的弹窗查看器，以及高对比度、反色、灰度、文字增强等无障碍设置。通过 ComfyUI Manager 或 git clone 到 custom_nodes 目录安装，依赖 ComfyUI 本体，不包含模型或推理功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 放大镜支持最高 10 倍缩放，形状/大小/边框可配置
- Inspector 面板实时显示并允许编辑悬停节点的 widget
- 弹窗查看器支持第二显示器，含导航、运行进度与错误 traceback 显示
- 无障碍套件：反色、灰度、文字缩放/加粗/发光/描边

## 适用场景

- 检查生成图像和节点连线的细节
- 在第二显示器上跟随查看当前运行的节点
- 降低视觉负担的画布查看辅助设置

## 场景标签

 · 领域:AIGC 工作流/UI 工具

## 证据(README 行号)

> L3: **A powerful, customizable magnifying glass extension for ComfyUI.**
> L14: *Inspect fine details in your generated images, node connections, and canvas with ease.*
> L71: ### Option 1: ComfyUI Manager (Recommended)

## 星数曲线

```mermaid
xychart-beta
    title "AEmotionStudio/ComfyUI-MagnifyGlass 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-26 24 → 2026-12-25 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5d18d88e75cb` · [字段定义](../../DATASET.md)*
