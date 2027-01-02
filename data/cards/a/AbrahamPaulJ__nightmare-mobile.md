# AbrahamPaulJ/nightmare-mobile

⭐ 640 · Kotlin · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · [官网](https://abrahampaulj.github.io/nightmare-mobile/) · 个人维护

**安卓本地离线 AI 图像/视频/音乐生成应用**

免费的 Android 应用，在 Snapdragon NPU 上离线运行 Stable Diffusion 1.5、SDXL、FLUX.2、Qwen Image、Wan 2.2 视频等 110+ 个模型，支持文本生图、图生图、inpaint、LoRA、ControlNet、ComfyUI 风格节点图、图生 3D（TRELLIS.2）与歌曲生成。模型需单独下载，无服务器、无账号。基于 Local Dream 的 C++ 推理服务器 fork，通过对 stable-diffusion.cpp 与 ggml Hexagon 后端的 180+ 补丁实现 NPU 支持；非 Snapdragon 芯片仅 SD 1.5 可在 CPU/GPU 上运行。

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

- 110+ 内置模型覆盖图像、视频（Wan 2.2/MiniMax H3）、音乐（ACE-Step）与 3D 生成
- ComfyUI 风格节点图针对触屏设计，结果可重开为生成流程
- INT8 NPU 加速、180+ 补丁适配 stable-diffusion.cpp 与 ggml Hexagon 后端
- 完整离线运行，无上传、无账号，可选本地 API 与内容过滤

## 适用场景

- 在没有网络的手机上生成和编辑图片
- 用手机上的节点流程串联多个模型生成视频和音乐
- 把 CivitAI 下载的 safetensors/GGUF 模型直接导入手机运行

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A free Android app for on-device AI image generation, video and music, fully offline.** Run Stable Diffusion 1.5, 
> L122: - **How**: more than 180 patches to stable-diffusion.cpp and ggml's Hexagon backend.
> L141: Android 12 or newer and, for most models, a Snapdragon with a Hexagon NPU (without one). Models are not in the APK

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 329 --> 648
    line [355, 360, 365, 369, 378, 395, 410, 422, 434, 444, 448, 457, 463, 470, 479, 483, 491, 497, 506, 514, 522, 528, 537, 550, 590, 622, 622]
```

2026-12-03 355 → 2027-01-02 622（+267）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `af5c2f2f5bd2` · [字段定义](../../DATASET.md)*
