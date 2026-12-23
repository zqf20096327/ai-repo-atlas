# AbrahamPaulJ/nightmare-mobile

⭐ 506 · Kotlin · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · 个人维护

**安卓手机上的 ComfyUI 式节点图，本地生成图像/视频/音乐**

面向 Android 手机的本地生成应用：以 ComfyUI 风格的触控节点图运行文生图、视频与音乐生成，基于 Snapdragon Hexagon NPU（部分芯片 INT8），无服务器、无账户、不上云。内置 CivitAI/Hugging Face 模型下载、inpaint/outpaint、ControlNet、IP-Adapter、LoRA、指令编辑与上行采样等工具；本地 API 兼容 AUTOMATIC1111 的 /sdapi/v1/txt2img。要求 Android 12+ 且搭载 Hexagon NPU 的 Snapdragon 芯片；无 Snapdragon 时可用导入的 SDXL MNN 或 SD 1.5 CPU 模型在 GPU/CPU 运行。模型不打包在 APK 内，按需下载。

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

- ComfyUI 风格节点图与一键 Default 视图，每个结果可还原为生成流程
- Wan 2.2 14B 双专家从存储流式加载，可在 12 GB 手机上运行
- 对 stable-diffusion.cpp 与 ggml Hexagon 后端超 180 个补丁，含 INT8 内核
- 本地 API 兼容 AUTOMATIC1111 /sdapi/v1/txt2img，可作为其他应用的图像生成器

## 适用场景

- 在手机上离线生成图像、视频和歌曲
- 用触控节点图编排多模型生成流程
- 在 CivitAI 下载的微调模型上直接出图，无需转换

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-style image and video generation on an Android phone, running on the Snapdragon NPU.**
> L5: touch. No server, no account, no cloud.

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 282 --> 526
    line [302, 311, 319, 323, 328, 336, 339, 343, 355, 360, 365, 369, 378, 395, 410, 422, 434, 444, 448, 457, 463, 470, 479, 483, 491, 497, 506]
```

2026-11-24 302 → 2026-12-23 506（+204）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2279efeef1b7` · [字段定义](../../DATASET.md)*
