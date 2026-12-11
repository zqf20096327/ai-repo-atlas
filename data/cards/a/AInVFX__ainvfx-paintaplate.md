# AInVFX/ainvfx-paintaplate

⭐ 279 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/AInVFX/ainvfx-paintaplate) · [官网](www.ainvfx.com/open-source/) · 组织维护

**给 VFX 合成师的 ComfyUI 节点包：首帧涂抹让擦除/添加/重打光贯穿整个镜头**

运行在本地 ComfyUI 上的视觉特效节点包，配套浏览器前端页面。在镜头首帧涂抹，用 FLUX 3 Image Klein 生成首帧编辑，LTX 2.5 将编辑扩展到整段镜头；支持对象擦除（SAM 3.1 定位）、按笔触添加内容、重打光，以及在空白底板上由自研 ainvfx-fluid 模型生成烟雾/火焰/水流等流体镜头。导出保留底板原格式、图层与未改动像素，支持 ProRes 4444 XQ、SDR 转 HDR（ACES2065-1 EXR）与 SeedVR2 上采样。限制：需 16 GB 以上 NVIDIA GPU、79 GB 模型磁盘与 64 GB RAM；Mac 用户被引导至 Runpod 云端运行。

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

- 首帧涂抹的编辑（Clean/Paint/Light）经 LTX 2.5 贯穿全镜头
- 空白底板上由 ainvfx-fluid 模型从关键帧生成流体镜头
- 导出保留底板格式、时间码、音频与未改动像素，支持 HDR EXR 与 ProRes 4444 XQ
- 内置遵循 OpenRV 习惯的审片查看器（OCIO 色彩、wipe 对比）

## 适用场景

- 去除镜头中的穿帮物体并重建背景
- 在实拍底板上添加或重打光元素并延展到整段
- 从空白底板绘制关键帧生成烟雾火焰流体镜头
- 把 SDR 底板转成 ACES HDR 并按原格式导出

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L15: Paint a plate is a visual effects tool that runs in ComfyUI, on your own machine, with open weights only. A plate i
> L21: |**Clean**|Removes the object under your stroke and regenerates the background behind it. Enable **Whole object** t
> L24: |**A fluid shot**|Starts from a blank plate. Paint your fluid (smoke, fire, water and more) in flat colours on a fe

## 星数曲线

```mermaid
xychart-beta
    title "AInVFX/ainvfx-paintaplate 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 106 --> 294
    line [121, 128, 136, 138, 146, 150, 155, 156, 159, 162, 163, 165, 167, 168, 171, 187, 212, 220, 223, 233, 252, 261, 268, 279, 279]
```

2026-11-12 121 → 2026-12-11 279（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `18e447d710c6` · [字段定义](../../DATASET.md)*
