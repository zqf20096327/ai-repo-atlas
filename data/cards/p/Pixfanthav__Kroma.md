# Pixfanthav/Kroma

⭐ 32 · Kotlin · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/Pixfanthav/Kroma) · 个人维护

**在骁龙手机 NPU 上离线运行图像生成模型的安卓应用**

Android 应用，通过自研 NPU 引擎 Kengine 在骁龙手机上以 fp16 或 INT8 权重运行图像生成模型，提示词与生成图像不出手机。支持 txt2img、img2img、inpainting、outpainting、×2 放大与带参考图的编辑，可在机转换 .safetensors/.gguf 微调模型，运行时加载 LoRA（含 LoKr/DoRA），另可通过 YuE2 生成带人声的歌曲。模型在应用内下载，下载后无需联网、无账号、无服务器；提供 APK 分发与源码构建文档，当前版本为 beta，仅在少数机型上验证过。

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

- 自研 Kengine 直接驱动骁龙 NPU，不依赖芯片厂商 AI 运行时或 SDK
- fp16 为默认权重，可切换 INT8（体积减半、更快）或 Q4
- LoRA（含 LoKr/DoRA）运行时加载，rank 上限 4096（SDXL 为 512）
- 非英语提示词在本地翻译为英文并建议 Danbooru 标签

## 适用场景

- 在手机上离线生成写实或动漫风格图像
- 在机加载 Civitai/Hugging Face 上的 LoRA 与微调模型
- 按风格与歌词生成带人声的歌曲

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L5: Kroma is an Android app that runs image generation models on the NPU of Snapdragon phones. It can run the image mode
> L20: * txt2img, img2img, inpainting, outpainting, ×2 upscale, and FLUX.2 Klein editing with up to 3 reference images.

## 星数曲线

```mermaid
xychart-beta
    title "Pixfanthav/Kroma 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1 --> 34
    line [3, 6, 10, 15, 22, 30, 32]
```

2026-12-10 3 → 2026-12-17 32（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b1d33a838740` · [字段定义](../../DATASET.md)*
