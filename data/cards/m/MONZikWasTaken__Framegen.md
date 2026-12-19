# MONZikWasTaken/Framegen

⭐ 266 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/MONZikWasTaken/Framegen) · [官网](https://chromewebstore.google.com/detail/framegen-frame-interpolat/hpdpcjakhclhljfdkpjolonjlopbdhfk) · 个人维护

**浏览器插件：为视频实时插帧，本地 WebGPU 运行**

Chrome/Firefox 浏览器扩展，在本地显卡上用 WebGPU 与手写 WGSL 实现视频实时神经插帧，可将 24 fps 视频提升至 2x-6x 帧率，每帧约 3-4 ms。内置 FlyHigh 引擎的 FlyHighFG2（0.77M 参数）与轻量 FlyHighFG2s（0.25M）网络。功能含动画模式、字幕保护、重复纹理修复、神经 2x 放大与画质模式。模型权重采用 CC BY-NC 4.0 许可，不支持 DRM 站点。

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

- 手写 WGSL 在原生 WebGPU 上实时插帧，模型仅 2.9 MB
- 支持 YouTube 及多数非 DRM 站点的任意 <video>，2x-6x 插帧
- 动画模式、字幕保护、重复图案修复等针对性处理
- 全部计算在本地显卡完成，不收集数据

## 适用场景

- 在浏览器里把 24 fps 电影或动画看得更流畅
- 为高刷新率显示器匹配视频帧率
- 给录屏和体育视频实时补帧

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L6: Framegen adds new frames between the real ones, so 24 fps video plays at 60, 120 or even 240 fps.
> L41: Under the hood is the FlyHigh engine with its FlyHighFG2 network
> L83: |**Upscale**|Neural 2x upscaling when the player is bigger than the video|

## 星数曲线

```mermaid
xychart-beta
    title "MONZikWasTaken/Framegen 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 215 --> 270
    line [219, 222, 223, 228, 232, 235, 242, 243, 246, 247, 249, 250, 252, 255, 258, 260, 262, 265, 266, 266]
```

2026-11-20 219 → 2026-12-19 266（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f3e815505ea8` · [字段定义](../../DATASET.md)*
