# AbrahamPaulJ/nightmare-mobile

⭐ 395 · Kotlin · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · 个人维护

**在 Android 手机 NPU 上以节点图运行图像/视频扩散模型**

面向 Android 手机的 ComfyUI 风格节点图应用，支持约 56 个文生图与视频扩散模型（SD1.5、SDXL、FLUX 系列、Z-Image、Qwen Image、Wan 2.2 视频等），在骁龙 Hexagon NPU 上离线运行，无需服务器或账号。内置 inpaint/outpaint、ControlNet、LoRA、IP-Adapter、ADetailer 等工具，可直接导入 CivitAI/Hugging Face 的 safetensors/GGUF 微调模型，并提供兼容 AUTOMATIC1111 /sdapi/v1 的本地 API。要求 Android 12 及以上且为骁龙芯片；非骁龙设备仅支持导入的 SDXL MNN 或 SD1.5 CPU 模型。以 APK 分发，许可证为 CC BY-NC 4.0。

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

- ComfyUI 风格触控节点图，含一步 Default 视图
- Wan 2.2 14B 通过双专家从存储流式加载，跑在 12 GB 手机上
- 对 stable-diffusion.cpp 与 ggml Hexagon 后端的 85 个补丁公开在 backend-patches/
- 本地 API 兼容 AUTOMATIC1111 /sdapi/v1/txt2img

## 适用场景

- 在手机上离线生成图像和短视频
- 用节点图编排 inpaint、ControlNet、LoRA 等工作流
- 把手机当作其他应用的本地图像生成后端

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-style image and video generation on an Android phone, running on the Snapdragon NPU.**
> L23: - **A real node graph, made for fingers**: ComfyUI's nodes and wires, with a one-step Default view when you just
> L68: Android 12 or newer and a Snapdragon with a Hexagon NPU. Models are not in the APK: each one downloads when you

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 187 --> 395
    line [204, 214, 217, 224, 229, 233, 237, 241, 248, 263, 277, 282, 293, 302, 311, 319, 323, 328, 336, 339, 343, 355, 360, 365, 369, 378, 378]
```

2026-11-08 204 → 2026-12-08 378（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a0ed79adfb0f` · [字段定义](../../DATASET.md)*
