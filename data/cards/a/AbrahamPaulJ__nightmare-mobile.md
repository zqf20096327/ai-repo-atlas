# AbrahamPaulJ/nightmare-mobile

⭐ 479 · Kotlin · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · 个人维护

**安卓手机上的 ComfyUI 式本地图像/视频/音乐生成节点图应用**

面向 Android 的本地生成应用：以触控优化的节点图组织 20 余个文生图模型、Wan 2.2/MiniMax H3 视频与 ACE-Step/YuE2 音乐模型，全部在骁龙 Hexagon NPU 或 Adreno GPU 上运行，无服务器、无账号、不上传数据。功能覆盖 inpaint/outpaint、ControlNet、LoRA、IP-Adapter、ADetailer、放大、本地 AUTOMATIC1111 兼容 API。模型不入 APK，按需下载；对 stable-diffusion.cpp 与 ggml 的 Hexagon 后端打了 85 个补丁。需 Android 12+ 且最好为骁龙芯片；非骁龙设备仅支持导入的 MNN/CPU 模型。许可为 CC BY-NC 4.0。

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

- 触控节点图运行 20 余个本地模型，覆盖图像、视频（Wan 2.2、MiniMax H3）与音乐（ACE-Step、YuE2）
- 骁龙 Hexagon NPU 上运行，Wan 2.2 14B 通过存储流式加载在 12GB 手机运行
- 提供 inpaint/outpaint、ControlNet、IP-Adapter、Segment Anything、ADetailer 等工具
- 本地 API 兼容 AUTOMATIC1111 /sdapi/v1/txt2img

## 适用场景

- 在手机上离线本地生成图像和视频
- 从 CivitAI 导入自己的 fine-tune 模型和 LoRA 直接使用
- 把手机作为其他应用的本地图像生成后端

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-style image and video generation on an Android phone, running on the Snapdragon NPU.**
> L5: touch. No server, no account, no cloud.
> L23: - **21 models, one phone, real times** (a Galaxy S25 Ultra, above): SD 1.5 in 3 to 7 s, SDXL at 1024x1024 in

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 257 --> 499
    line [277, 282, 293, 302, 311, 319, 323, 328, 336, 339, 343, 355, 360, 365, 369, 378, 395, 410, 422, 434, 444, 448, 457, 463, 470, 479]
```

2026-11-20 277 → 2026-12-19 479（+202）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `383772930ec0` · [字段定义](../../DATASET.md)*
