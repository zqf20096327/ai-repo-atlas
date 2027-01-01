# SeBL4RD/SeBL4RD-Stable_Craft

⭐ 15 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/SeBL4RD/SeBL4RD-Stable_Craft) · 个人维护

**PhotoCraft 套索 AI 图像编辑伴侣应用，本地 ComfyUI 驱动**

面向 PhotoCraft 用户的本地图像编辑伴侣：在 PhotoCraft 中绘制套索选区并输入描述，StableCraft 通过其本地控制通道读取选区、插入带蒙版与羽化的新图层；生成由 ComfyUI 通过 HTTP 驱动，全部本地运行，不修改或分叉 PhotoCraft。支持 EDIT/T2I/IMG2IMG 三种模式、按层持久画廊、批量 16 张、XYZ plot、本地打标（image→prompt）、OpenPose 姿态控制与 LoRA 管理，内置按需模型定位/下载管理器。提供 Windows 一键安装脚本与 Linux venv 安装脚本，支持英/法双语界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 套索选区→prompt→编辑结果以带蒙版羽化的新图层回插 PhotoCraft
- 6 个模型家族配置（FLUX.3/2、Krea 2、Qwen Image 2.1、MOSS-Image、MiniMax H3），含 GGUF 量化档案
- 本地打标（Florence-2/CapRL/JoyCaption）、元数据查看器与 2D OpenPose 骨骼编辑器
- 按需模型 Locate/Download 管理器与 custom nodes 自动检查

## 适用场景

- 在 PhotoCraft 里用套索圈选区域做局部重绘或物体移除
- 纯文本生图并以图层形式插入现有作品
- 用本地视觉模型给图片自动生成 prompt

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Stable.art's lasso editing, inside PhotoCraft, powered by ComfyUI.**
> L5: StableCraft is a companion app for PhotoCraft: draw a lasso around an area, describe
> L7: on your own GPU, with ComfyUI as the generation engine.

## 星数曲线

```mermaid
xychart-beta
    title "SeBL4RD/SeBL4RD-Stable_Craft 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2027-01-01"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-02 13 → 2027-01-01 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3a2d74abb4b0` · [字段定义](../../DATASET.md)*
