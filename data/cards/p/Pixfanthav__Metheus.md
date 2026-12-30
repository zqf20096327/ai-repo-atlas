# Pixfanthav/Metheus

⭐ 96 · Kotlin · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Pixfanthav/Metheus) · 个人维护

**在 Android 手机 NPU 上离线运行图像与音乐生成**

Metheus 是一个 Android 应用，在骁龙、天玑及部分 Galaxy 手机的 NPU 上运行图像生成模型（Krea 2、Anima、Z-Image、SDXL、FLUX.2 Klein、MOSS-Image）与音乐生成模型 YuE2，支持 fp16/INT8/Q4 权重、LoRA/LoKr/DoRA 运行时加载、手机端微调转换，以及 txt2img/img2img/inpainting/outpainting/放大/参考图编辑等功能。自带 NPU 引擎 Kengine，不依赖芯片厂商 AI SDK。提供本地图片 API（127.0.0.1:8081）供本机其他应用调用。模型下载后可完全离线运行。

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

- 自有 NPU 引擎 Kengine，不依赖芯片厂商 AI runtime/SDK
- 支持 fp16/INT8/Q4 权重与运行时 LoRA（含 LoKr、DoRA）
- txt2img、img2img、inpainting、outpainting、×2 放大与参考图编辑
- 本地 127.0.0.1:8081 图片 API 供 SillyTavern 等本机应用调用

## 适用场景

- 在手机上无网络生成图像与歌曲
- 从 Civitai/Hugging Face 加载 LoRA 做本地创作
- 给本机 SillyTavern 等应用提供图片生成接口

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: Metheus (formerly Kroma) is an Android app that runs image generation models on the NPU of Snapdragon phones. It can
> L50: A Snapdragon phone with 12 GB of RAM or more is recommended; phones with 8 GB have not been tested. The image model
> L132: The app is under the GPL-3.0 license (`LICENSE`, `LICENSE.NOTE.md`). Each model has its own license; the full text

## 星数曲线

```mermaid
xychart-beta
    title "Pixfanthav/Metheus 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 33 --> 101
    line [38, 39, 41, 49, 56, 62, 67, 72, 74, 76, 83, 96]
```

2026-12-18 38 → 2026-12-30 96（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4c0959b7ec31` · [字段定义](../../DATASET.md)*
