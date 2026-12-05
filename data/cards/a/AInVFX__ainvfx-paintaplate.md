# AInVFX/ainvfx-paintaplate

⭐ 233 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/AInVFX/ainvfx-paintaplate) · [官网](www.ainvfx.com/open-source/) · 组织维护

**VFX 视效师在 ComfyUI 中对镜头首帧涂抹编辑并贯穿全片的工具包**

以 ComfyUI 节点包与浏览器前端形式运行的视效（VFX）工具：在镜头首帧上涂抹以擦除物体、添加内容或重新打光，编辑经视频模型延展到整个镜头；在空白底板上可涂抹生成烟雾、火焰、水体等流体镜头。使用 FLUX 图像模型编辑首帧、LTX 视频模型延展全片、SAM 做分割跟踪，仅使用开放权重模型在本地机器运行。要求 NVIDIA GPU 至少 16 GB 显存、79 GB 模型磁盘空间，导出保留底板原格式与未触及像素。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 涂抹式擦除/添加/重打光，编辑贯穿整个镜头
- 空白底板上涂抹生成流体镜头（自研 ainvfx-fluid 模型）
- 导出保留底板格式、层、时间码与全部未触及像素，支持 ProRes 4444 XQ 与 ACES EXR HDR
- 提供 OpenRV 风格审看界面与 OCIO 色彩管理

## 适用场景

- 在实拍镜头上做物体擦除、集合延展或绿幕替换
- 为镜头绘制烟雾火焰等流体效果
- 将 SDR 底板转为 ACES 半浮点 EXR HDR 帧
- 没有本地 GPU 时在 Runpod 云端运行整套流程

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L15: Paint a plate is a visual effects tool that runs in ComfyUI, on your own machine, with open weights only. A plate i
> L31: - **ComfyUI v0.45.3 or newer**, with ComfyUI-LTXVideo.
> L32: - **An NVIDIA GPU with 16 GB of VRAM** at least. 16 GB is the tested minimum: every tool runs there, more slowly, b

## 星数曲线

```mermaid
xychart-beta
    title "AInVFX/ainvfx-paintaplate 星数(近 22 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 67 --> 248
    line [82, 104, 121, 128, 136, 138, 146, 150, 155, 156, 159, 162, 163, 165, 167, 168, 171, 187, 212, 220, 223, 233]
```

2026-11-10 82 → 2026-12-05 233（+151）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ef7a2a76c67d` · [字段定义](../../DATASET.md)*
