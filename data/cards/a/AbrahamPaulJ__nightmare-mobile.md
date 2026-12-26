# AbrahamPaulJ/nightmare-mobile

⭐ 528 · Kotlin · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · 个人维护

**安卓手机 NPU 上的 ComfyUI 式图像/视频/音乐生成应用**

面向 Android 的本地生成应用：以触屏友好的节点图编排图像、视频与音乐生成，模型在骁龙 Hexagon NPU（含 INT8 模式）上运行，也可回退到 GPU/CPU。支持 50 余个图像模型（SD1.5、SDXL、FLUX.2、Qwen Image 等）、Wan 2.2 视频与 ACE-Step 等音乐模型，含 inpaint、ControlNet、LoRA、Segment Anything 抠图等工具；模型不打包在 APK 内，按需下载。需 Android 12+ 及骁龙芯片，非骁龙芯片仅支持导入的 CPU 模型。基于 Local Dream 的 fork，许可证为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ComfyUI 风格节点图，为触屏设计，提供一键 Default 视图
- 模型在骁龙 Hexagon NPU 上运行，部分芯片支持 INT8 模式，非骁龙芯片可用 GPU/CPU 运行导入模型
- 覆盖图像、视频（Wan 2.2）与音乐（ACE-Step/YuE2）生成，支持 inpaint、ControlNet、LoRA 等编辑工具
- 本地 API 兼容 AUTOMATIC1111 的 /sdapi/v1/txt2img，可离线运行

## 适用场景

- 在手机上离线用节点图流程生成图像、视频和音乐
- 在无云端、不上传的环境下进行本地图像编辑（inpaint、抠图、放大）
- 让其他应用把手机当作 AUTOMATIC1111 兼容的图像生成后端
- 直接在应用内从 CivitAI/Hugging Face 下载 checkpoint 与 LoRA 并即插即用

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-style image and video generation on an Android phone, running on the Snapdragon NPU.**
> L27: - **A real node graph, made for fingers**: ComfyUI's nodes and wires, with a one-step Default view when you just

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 303 --> 548
    line [323, 328, 336, 339, 343, 355, 360, 365, 369, 378, 395, 410, 422, 434, 444, 448, 457, 463, 470, 479, 483, 491, 497, 506, 514, 522, 528]
```

2026-11-27 323 → 2026-12-26 528（+205）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fc2e55b7625e` · [字段定义](../../DATASET.md)*
