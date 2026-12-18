# MONZikWasTaken/Framegen

⭐ 266 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/MONZikWasTaken/Framegen) · [官网](https://chromewebstore.google.com/detail/framegen-frame-interpolat/hpdpcjakhclhljfdkpjolonjlopbdhfk) · 个人维护

**浏览器视频实时神经插帧扩展：24-30fps 升至 60-240fps**

Chrome/Firefox 浏览器扩展，对页面任意 <video> 元素做实时神经插帧，输出 2x-6x 倍率或精确对齐显示器刷新率，含动画模式（不做持帧混合）、字幕保护、重复纹理修复与 2x 神经放大。推理由自研 FlyHigh 引擎的 WGSL 内核在 WebGPU 上运行，模型 FlyHighFG2 约 0.77M 参数（集成 GPU 用 0.25M 轻量版），全程本地执行、无服务器无遥测。提供 Web Store/AMO 安装与手动加载解包两种方式；不支持 DRM 视频（Netflix 等）。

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

- 手写 WGSL 内核运行于原生 WebGPU，单帧插值约 3-4 ms
- FlyHighFG2 模型约 0.77M 参数，集成 GPU 自动切换 0.25M 轻量版
- 动画模式识别二/三帧持有的手绘帧，不做跨帧混合
- 无 shader-f16 的 GPU 回退 f32 内核，画面相同、速度较慢

## 适用场景

- 在浏览器观看 24fps 电影或动画时实时补帧到 60-240fps
- 插值屏幕录像、体育等在线视频
- 用动画模式与 cadence 平滑改善动漫观感
- 对低分辨率视频做 2x 神经放大

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Smooth video in your browser.** An extension that turns 24 to 30 fps video into 60 to 240 fps in real time, with a
> L6: neural network running on your GPU. No servers, no accounts, nothing leaves your computer.
> L32: Since 2.0 the generation runs on the FlyHigh engine: its WGSL kernels
> L33: compiled to WebAssembly, with the engine's Pacer deciding what to show on every display tick. The network is

## 星数曲线

```mermaid
xychart-beta
    title "MONZikWasTaken/Framegen 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18"]
    y-axis "stars" 215 --> 270
    line [219, 222, 223, 228, 232, 235, 242, 243, 246, 247, 249, 250, 252, 255, 258, 260, 262, 265, 266]
```

2026-11-19 219 → 2026-12-18 266（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `483c20c060de` · [字段定义](../../DATASET.md)*
