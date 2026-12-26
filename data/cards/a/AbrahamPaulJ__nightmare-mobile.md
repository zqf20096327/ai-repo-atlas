# AbrahamPaulJ/nightmare-mobile

⭐ 528 · Kotlin · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · 个人维护

**在安卓手机 NPU 上本地生成图像/视频/音乐的节点图应用**

面向安卓用户的 ComfyUI 式节点图应用，在骁龙 Hexagon NPU 上本地运行文生图、视频与音乐生成模型（FLUX.2、Z-Image、Qwen Image、SDXL、Wan 2.2、ACE-Step 等 50+ 模型），无需服务器或云服务。关键机制：对 stable-diffusion.cpp/ggml Hexagon 后端的 180+ 补丁、INT8 NPU 内核、Wan 2.2 14B 从存储流式加载、CivitAI/Hugging Face 模型站内下载且免转换导入、本地 API 兼容 A1111。限制：需 Android 12+ 与骁龙 Hexagon NPU，非骁龙芯片仅支持导入的 SDXL MNN 模型；许可为 CC BY-NC 4.0。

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

- ComfyUI 式节点图，触摸设计，含一步 Default 视图
- 骁龙 Hexagon NPU 上运行 50+ 图像/视频模型及 INT8 模式
- 音乐生成：ACE-Step 1.5、YuE2、ACE-Music V1 Flash
- 离线运行，无上传；本地 API 兼容 A1111 /sdapi/v1/txt2img

## 适用场景

- 手机上离线本地生成图像、视频和歌曲
- 在触屏上用节点图编排多模型生成流程
- 把手机作为其他应用的本地图像生成后端
- 直接在手机上运行 CivitAI 微调模型与 LoRA

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-style image and video generation on an Android phone, running on the Snapdragon NPU.**
> L4: FLUX.2, Z-Image, Qwen Image, SDXL, Ideogram 4, Wan 2.2 video and over 50 more models, as a node graph made for
> L27: - **A real node graph, made for fingers**: ComfyUI's nodes and wires, with a one-step Default view when you just

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 303 --> 548
    line [323, 328, 336, 339, 343, 355, 360, 365, 369, 378, 395, 410, 422, 434, 444, 448, 457, 463, 470, 479, 483, 491, 497, 506, 514, 522, 528]
```

2026-11-27 323 → 2026-12-26 528（+205）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9923d24564e9` · [字段定义](../../DATASET.md)*
