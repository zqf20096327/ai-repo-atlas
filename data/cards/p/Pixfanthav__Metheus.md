# Pixfanthav/Metheus

⭐ 49 · Kotlin · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Pixfanthav/Metheus) · 个人维护

**在骁龙 NPU 上离线生图的 Android 应用**

Metheus 是一个 Android 应用，在骁龙手机的 NPU 上以自有引擎 Kengine 运行图像生成模型，不依赖芯片厂商的 AI 运行时或 SDK。支持 Krea 2 Turbo、Anima、SDXL、FLUX.2 Klein、MOSS-Image、Z-Image 等模型的 fp16/INT8/Q4 权重，覆盖 txt2img、img2img、inpainting、outpainting、×2 upscale 与参考图编辑，运行时加载 LoRA（含 LoKr/DoRA），YuE2 可从风格与歌词生成歌曲。提示词与生成图像不离开手机，模型下载后可完全离线使用。通过 APK 安装，模型按需在应用内下载（数 GB 至数十 GB）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在骁龙 NPU 上运行 fp16/INT8/Q4 权重的图像生成模型
- 运行时加载 LoRA/LoKr/DoRA，支持 .safetensors 与 .gguf 微调在手机上转换
- 本地 127.0.0.1:8081 图片 API，可供 SillyTavern 等应用调用
- 模型下载后完全离线，无账号无服务器

## 适用场景

- 在骁龙手机上不联网生成图片
- 为手机上的 SillyTavern 等应用提供本地图片 API
- 在手机上加载 LoRA 和微调模型出图
- 离线翻译多语言提示词并建议 Danbooru 标签

## 场景标签

`图像生成` `模型量化` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: Metheus (formerly Kroma) is an Android app that runs image generation models on the NPU of Snapdragon phones. It can
> L50: A Snapdragon phone with 12 GB of RAM or more is recommended; phones with 8 GB have not been tested. The image model

## 星数曲线

```mermaid
xychart-beta
    title "Pixfanthav/Metheus 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 37 --> 50
    line [38, 39, 41, 49]
```

2026-12-18 38 → 2026-12-21 49（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `abc11a1cf8c7` · [字段定义](../../DATASET.md)*
