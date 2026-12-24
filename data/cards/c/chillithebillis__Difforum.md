# chillithebillis/Difforum

⭐ 11 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/chillithebillis/Difforum) · 个人维护

**用时间轴绘制镜头并调用模型渲染动画的 ComfyUI 节点包**

一个 ComfyUI 节点包，延续 Deforum 的反馈循环机制（末帧位移、局部重绘、提示词在场景间迁移），并加入可用鼠标绘制的时间轴、秒级 previz 预览和当前模型后端。Director 节点管理场景、25 种相机预设、关键帧与能量曲线；一条 direction 线驱动所选渲染器，相机可导出到 After Effects 与 Blender。通过 ComfyUI Manager 或 git clone 安装，附带 29 个模板。文档注明部分功能（如 ControlNet 跟随运动）尚不完善。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Director 时间轴：鼠标绘制场景、相机移动、关键帧与能量曲线
- Previz 预览可在渲染前数秒内查看整段镜头
- 支持 Z-Image、Flux、SDXL、MiniMax H3、LTX-2 等模型作为渲染后端
- 相机导出到 After Effects 与 Blender，并提供 2K 上采样节点

## 适用场景

- 在时间轴上编排多场景提示词动画并渲染
- 将已有视频素材用图像模型做风格重绘
- 制作随音乐节奏变化的相机动画
- 把相机数据导入 After Effects 或 Blender 做后期合成

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: A ComfyUI node pack. Draw the scenes, the camera and the timing with the mouse,
> L42:  - **any image model** (Z-Image, Flux, SDXL) → the Deforum feedback look, or a **Restyle** of a video;

## 星数曲线

```mermaid
xychart-beta
    title "chillithebillis/Difforum 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-10-18 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b78d5d6a8cb8` · [字段定义](../../DATASET.md)*
