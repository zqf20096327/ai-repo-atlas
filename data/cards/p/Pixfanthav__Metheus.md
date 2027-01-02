# Pixfanthav/Metheus

⭐ 110 · Kotlin · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Pixfanthav/Metheus) · 个人维护

**在安卓手机 NPU 上离线运行图像与音乐生成模型**

Android 应用，将图像生成模型（Krea 2、Anima、SDXL、FLUX.2 Klein、MOSS-Image、Z-Image）与音乐生成模型 YuE2 直接运行在骁龙、天玑及部分 Galaxy 手机的 NPU 上，使用自研 NPU 引擎 Kengine，不依赖芯片厂商 SDK。支持 fp16/INT8/Q4 权重、LoRA/LoKr/DoRA 运行时加载、txt2img/img2img/inpainting/outpainting/放大与参考图编辑，模型下载后可完全离线使用，提示词与生成图片不出手机。提供 APK 安装，另含 MediaTek 与 Galaxy 专版技术演示。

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

- 自研 NPU 引擎 Kengine，无需芯片厂商 AI runtime/SDK，支持 fp16/INT8/Q4
- 支持 LoRA/LoKr/DoRA 运行时加载及 .safetensors/.gguf 微调在手机端转换
- txt2img、img2img、inpainting、outpainting、×2 放大与最多 3 张参考图编辑
- 本地图片 API（127.0.0.1:8081）供 SillyTavern 等应用调用；模型下载后离线可用

## 适用场景

- 在没有网络的环境下用手机生成图像
- 在手机上加载 Civitai/Hugging Face 的 LoRA 与微调模型
- 给本机 SillyTavern 等应用提供图片生成接口
- 在手机上从歌词和风格生成带人声的歌曲

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: Metheus (formerly Kroma) is an Android app that runs image generation models on the NPU of Snapdragon phones. It can
> L24: * txt2img, img2img, inpainting (a tap picks a thing for the mask), outpainting, ×2 upscale, and FLUX.2 Klein editin

## 星数曲线

```mermaid
xychart-beta
    title "Pixfanthav/Metheus 星数(近 15 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 32 --> 110
    line [38, 39, 41, 49, 56, 62, 67, 72, 74, 76, 83, 96, 100, 104, 104]
```

2026-12-18 38 → 2027-01-02 104（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e326b050e047` · [字段定义](../../DATASET.md)*
