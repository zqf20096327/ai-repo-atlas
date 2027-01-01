# AbrahamPaulJ/nightmare-mobile

⭐ 622 · Kotlin · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · [官网](https://abrahampaulj.github.io/nightmare-mobile/) · 个人维护

**Android 端离线 AI 图像/视频/音乐生成应用**

面向 Android 手机的本地生成应用：在 Snapdragon Hexagon NPU 上离线运行文生图、图像编辑、重绘、视频与音乐生成，内置 110 余个可下载模型，支持从 CivitAI 导入 FLUX.2/Z-Image/Qwen Image 等家族的 checkpoint 与 LoRA，无需转换；提供触摸版 ComfyUI 风格节点图、ControlNet/IP-Adapter/ADetailer 等编辑工具，并暴露兼容 AUTOMATIC1111 的本地 API。要求 Android 12+ 且为指定 Snapdragon 芯片，模型不随 APK 分发，构建需 NDK/Rust/CMake。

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

- 在 Snapdragon NPU 上离线运行图像、视频与音乐生成，模型按需下载
- 支持 CivitAI checkpoint（.safetensors/GGUF）与 LoRA 免转换导入
- 触摸版节点图与一键 Default 视图，结果可回溯为生成流程
- 本地 API 兼容 AUTOMATIC1111 /sdapi/v1/txt2img

## 适用场景

- 在没有网络时用手机离线生成图片、短视频和歌曲
- 用 ComfyUI 风格节点在手机上搭建自己的生成流程
- 把 CivitAI 下载的微调模型直接导入手机运行

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A free Android app for on-device AI image generation, video and music, fully offline.** Run Stable Diffusion 1.5, 
> L91: Android 12 or newer and a Snapdragon with a Hexagon NPU. Models are not in the APK: each one downloads when you

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 316 --> 649
    line [343, 355, 360, 365, 369, 378, 395, 410, 422, 434, 444, 448, 457, 463, 470, 479, 483, 491, 497, 506, 514, 522, 528, 537, 550, 590, 622]
```

2026-12-02 343 → 2027-01-01 622（+279）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `06a8160fbb4a` · [字段定义](../../DATASET.md)*
