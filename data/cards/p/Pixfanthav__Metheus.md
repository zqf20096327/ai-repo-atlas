# Pixfanthav/Metheus

⭐ 72 · Kotlin · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Pixfanthav/Metheus) · 个人维护 · 中文 README

**在骁龙/天玑/部分 Galaxy NPU 上离线生成图像与音乐的 Android 应用**

一个在手机 NPU 上本地运行图像生成与音乐生成模型的 Android 应用，支持 Krea 2、Anima、SDXL、FLUX.2 Klein、MOSS-Image、Z-Image 与 YuE2，提供 fp16/INT8/Q4 量化、运行时加载 LoRA（含 LoKr/DoRA）、.safetensors 与 .gguf 微调的在机转换，以及 txt2img、img2img、inpainting、outpainting、放大与参考图编辑。自带 NPU 引擎 Kengine，不依赖芯片厂商 SDK；模型下载后可完全离线使用，提示词与生成图片不离开手机。面向拥有相应 SoC 手机的终端用户，通过 APK 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fp16/INT8/Q4 权重可选，.safetensors 与 .gguf 微调在手机上转换
- 运行时加载 LoRA（含 LoKr、DoRA），支持 Civitai 与 Hugging Face 内置浏览器
- 本地图片 API（127.0.0.1:8081）供 SillyTavern 等应用调用
- 内置多语言提示词翻译、Danbooru 标签建议与内容过滤器

## 适用场景

- 在没有网络的情况下在手机上生成图片
- 本地为 SillyTavern 等应用提供图片生成接口
- 在手机上给歌曲生成带人声的演唱（YuE2）
- 加载 LoRA 与微调模型定制出图风格

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L7: Metheus (formerly Kroma) is an Android app that runs image generation models on the NPU of Snapdragon phones. It can
> L24: * txt2img, img2img, inpainting (a tap picks a thing for the mask), outpainting, ×2 upscale, and FLUX.2 Klein editin
> L50: A Snapdragon phone with 12 GB of RAM or more is recommended; phones with 8 GB have not been tested. The image model

## 星数曲线

```mermaid
xychart-beta
    title "Pixfanthav/Metheus 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 35 --> 75
    line [38, 39, 41, 49, 56, 62, 67, 72]
```

2026-12-18 38 → 2026-12-25 72（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c72f739f2d13` · [字段定义](../../DATASET.md)*
