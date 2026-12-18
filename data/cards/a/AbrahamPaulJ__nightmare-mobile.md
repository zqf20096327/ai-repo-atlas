# AbrahamPaulJ/nightmare-mobile

⭐ 470 · Kotlin · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · 个人维护

**在 Android 手机 NPU 上以节点图本地生成图像/视频/音乐**

Android 应用，以 ComfyUI 风格的触控节点图在骁龙 Hexagon NPU 上本地运行图像、视频与音乐生成模型（SD1.5、SDXL、Qwen Image、Wan 2.2、ACE-Step 等 50 余个），无需服务器与云端账号。内置 inpaint/outpaint、ControlNet、LoRA、IP-Adapter、ADetailer、放大等工具，支持直接导入 CivitAI 的 .safetensors/GGUF 微调模型与本地 AUTOMATIC1111 兼容 API。要求 Android 12+ 且为骁龙芯片；非骁龙设备仅支持 GPU/CPU 跑导入的 SD 模型。模型不含在 APK 内，按需下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ComfyUI 风格节点图，专为触控设计，含一步出图 Default 视图
-  Snapdragon Hexagon NPU 本地推理，覆盖文生图/视频/音乐生成
- 直接导入 CivitAI/Hugging Face 的 .safetensors 与 GGUF 微调，无需转换
- 本地 API 兼容 AUTOMATIC1111 /sdapi/v1/txt2img

## 适用场景

- 在手机上离线生成图片、短视频和歌曲
- 用触控节点图搭建多模型组合的生成流程
- 把手机作为其他应用的本地图像生成后端

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-style image and video generation on an Android phone, running on the Snapdragon NPU.**
> L23: - **21 models, one phone, real times** (a Galaxy S25 Ultra, above): SD 1.5 in 3 to 7 s, SDXL at 1024x1024 in
> L31: - **A real node graph, made for fingers**: ComfyUI's nodes and wires, with a one-step Default view when you just

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 243 --> 490
    line [263, 277, 282, 293, 302, 311, 319, 323, 328, 336, 339, 343, 355, 360, 365, 369, 378, 395, 410, 422, 434, 444, 448, 457, 463, 470]
```

2026-11-19 263 → 2026-12-18 470（+207）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d4167d77f2ff` · [字段定义](../../DATASET.md)*
