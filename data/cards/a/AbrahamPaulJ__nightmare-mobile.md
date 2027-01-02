# AbrahamPaulJ/nightmare-mobile

⭐ 622 · Kotlin · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · [官网](https://abrahampaulj.github.io/nightmare-mobile/) · 个人维护

**Android 端本地离线 AI 图像/视频/音乐生成应用**

一款免费 Android 应用，在手机端离线运行 Stable Diffusion 1.5、SDXL、FLUX.2、Qwen Image 等图像模型，以及 Wan 2.2、MiniMax H3 视频模型和 ACE-Step 音乐模型，应用内提供 110+ 可下载模型并支持从 CivitAI 导入 .safetensors/GGUF 微调模型。功能覆盖文生图、图生图、inpainting、ControlNet、IP-Adapter、LoRA、放大、指令编辑和 ComfyUI 风格节点图。主要依赖骁龙 Hexagon NPU，无骁龙芯片的手机仅 SD 1.5 可在 CPU/GPU 上实验性运行；部分模型需 12GB 内存。模型需逐一下载，APK 内不含模型。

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

- 110+ 内置模型，支持 CivitAI 检查点免转换导入
- ComfyUI 风格触控节点图，含单步 Default 视图
- 骁龙 NPU 运行，含 INT8 加速与存储流式加载 14B 视频模型
- 本地 API 兼容 AUTOMATIC1111 /sdapi/v1/txt2img

## 适用场景

- 在手机上离线生成图片、短视频和歌曲，无需云端服务
- 导入自己的 CivitAI 微调模型和 LoRA 在手机上出图
- 用触控节点图搭建多模型工作流
- 把手机作为其他应用的本地图像生成后端

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A free Android app for on-device AI image generation, video and music, fully offline.** Run Stable Diffusion 1.5, 
> L5: over 110 ready models, plus your own from CivitAI, with ComfyUI-style nodes made for touch. Download a model once: a
> L107: Android 12 or newer and, for most models, a Snapdragon with a Hexagon NPU (without one). Models are not in the APK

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `cd8049ddfdc1` · [字段定义](../../DATASET.md)*
