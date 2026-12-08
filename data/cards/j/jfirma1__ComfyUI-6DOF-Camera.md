# jfirma1/ComfyUI-6DOF-Camera

⭐ 10 · JavaScript · 推送 2026-05-26 · [GitHub](https://github.com/jfirma1/ComfyUI-6DOF-Camera) · 个人维护

**ComfyUI 插件：360° 全景内 6DOF 相机控制与角色摆放**

一个 ComfyUI 自定义节点，将 2D 全景图转为可交互 3D 环境：用户可自由移动虚拟相机（位置 X/Y/Z 与 Pitch/Yaw/Roll），在场景中放置可摆姿势的骨骼角色块，并通过内嵌 Three.js 查看器实时预览点云。渲染输出渲染视图、背景图、OpenPose 骨架图、深度图、修补掩码与采样图，配合 6DOF Inverse 节点把编辑结果贴回原全景。面向使用 ComfyUI 做图像生成/修补工作流的创作者，依赖 ComfyUI 已有的 torch/numpy/PIL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6DOF 相机控制与内嵌 Three.js 实时交互查看器
- 可摆姿势的 IK 骨骼角色块及自定义 OBJ/GLB 网格替换
- 完整输出套件：渲染视图/深度/OpenPose/修补掩码/采样图
- 6DOF Inverse 节点按像素位置贴回原全景

## 适用场景

- 为实拍预演虚拟相机机位与演员站位
- 从单张全景生成多角度画面并修补后贴回
- 配合 ControlNet OpenPose+depth 在 3D 空间精确放置角色
- 渲染多视角合成数据用于 NeRF/3DGS 训练

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: A custom node for ComfyUI that transforms a 2D panoramic image into an interactive 3D environment. Move a virtual ca
> L12: - **Full Output Suite** — Produces a rendered view, a clean background without the character, an OpenPose skeleton 

## 星数曲线

```mermaid
xychart-beta
    title "jfirma1/ComfyUI-6DOF-Camera 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-08"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-06 10 → 2026-12-08 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `83883134cf02` · [字段定义](../../DATASET.md)*
