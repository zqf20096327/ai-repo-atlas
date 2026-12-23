# AbrahamPaulJ/nightmare-mobile

⭐ 506 · Kotlin · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · 个人维护

**在安卓手机 NPU 上以节点图本地生成图像/视频/音乐**

一款 Android 应用，提供 ComfyUI 风格的触摸节点图，在骁龙 Hexagon NPU 上本地运行文本到图像、视频与音乐生成，覆盖 FLUX.2、Z-Image、SDXL、Wan 2.2、ACE-Step 等模型，无服务器、无账号、不上传数据。引擎源自 Local Dream 的 C++ 推理服务器分叉，作者对 stable-diffusion.cpp 与 ggml Hexagon 后端做了 85 项补丁，并实现存储流式加载使 14B 视频模型可在 12 GB 内存手机上运行。提供 APK 下载，模型按需在应用内下载；许可为 CC BY-NC 4.0。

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

- ComfyUI 风格触摸节点图，支持一键 Default 视图
- 图像、视频（含音频）、音乐生成均在手机 NPU/GPU 本地运行
- 支持 CivitAI/Hugging Face 的 safetensors 与 GGUF 微调直接导入，无需转换
- 本地 API 兼容 AUTOMATIC1111 /sdapi/v1/txt2img

## 适用场景

- 在手机上离线本地生成图像和视频
- 用文字与歌词在手机上生成歌曲
- 对照片做 inpaint、背景移除、换背景等编辑
- 把手机作为其他应用的本地图像生成后端

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-style image and video generation on an Android phone, running on the Snapdragon NPU.**
> L5: touch. No server, no account, no cloud.
> L46: The app started from Local Dream's NPU server (SD 1.5 and SDXL) and its early DiT engine (FLUX.2 Klein and

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 282 --> 526
    line [302, 311, 319, 323, 328, 336, 339, 343, 355, 360, 365, 369, 378, 395, 410, 422, 434, 444, 448, 457, 463, 470, 479, 483, 491, 497, 506]
```

2026-11-24 302 → 2026-12-23 506（+204）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2d2391f6021e` · [字段定义](../../DATASET.md)*
