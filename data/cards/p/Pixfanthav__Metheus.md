# Pixfanthav/Metheus

⭐ 56 · Kotlin · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Pixfanthav/Metheus) · 组织维护

**在骁龙手机 NPU 上离线运行图像生成模型的 Android 应用**

Metheus 是一个 Android 应用，在骁龙手机的 NPU 上运行图像生成模型，支持 fp16 权重原样运行或 INT8/Q4 量化加速。生成内容包括 Krea 2、Anima、SDXL、FLUX.2 Klein、MOSS-Image、Z-Image 等模型，另有 YuE2 生成带人声的歌曲。功能覆盖 txt2img、img2img、inpainting、outpainting、超分、参考图编辑、LoRA 运行时加载、手机端转换 .safetensors/.gguf 微调模型。提示词与生成图像不离开手机，模型下载后可完全离线使用，无需账号与服务器。面向骁龙旗舰手机用户，APK 直接安装。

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

- 自有 NPU 引擎 Kengine，不依赖芯片厂商 AI 运行时或 SDK
- 支持 LoRA（含 LoKr/DoRA）运行时加载及手机端转换微调模型
- 本地图片 API（127.0.0.1:8081）供 SillyTavern 等应用调用
- 模型下载后完全离线运行，提示词与图像不出手机

## 适用场景

- 在没有网络的情况下在手机上生成图片
- 在手机上加载 Civitai/Hugging Face 的 LoRA 与微调模型
- 为手机上的 SillyTavern 等应用提供本地图片生成
- 用文字风格与歌词在手机上生成带人声的歌曲

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: Metheus (formerly Kroma) is an Android app that runs image generation models on the NPU of Snapdragon phones. It can
> L24: * txt2img, img2img, inpainting (a tap picks a thing for the mask), outpainting, ×2 upscale, and FLUX.2 Klein editin
> L50: A Snapdragon phone with 12 GB of RAM or more is recommended; phones with 8 GB have not been tested. The image model

## 星数曲线

```mermaid
xychart-beta
    title "Pixfanthav/Metheus 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 37 --> 57
    line [38, 39, 41, 49, 56]
```

2026-12-18 38 → 2026-12-22 56（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `82ab8aedbc6d` · [字段定义](../../DATASET.md)*
