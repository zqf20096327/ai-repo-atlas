# AbrahamPaulJ/nightmare-mobile

⭐ 483 · Kotlin · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · 组织维护

**Android 本地 NPU 图像/视频/音乐生成的节点图应用**

面向 Android 手机的 ComfyUI 风格节点图应用，在骁龙 Hexagon NPU 上本地运行文生图、视频与音乐生成模型，支持 FLUX.2、Z-Image、Qwen Image、SDXL、Wan 2.2、MiniMax H3、ACE-Step 等 50 余个模型。提供触控节点画布、inpaint/outpaint、ControlNet、LoRA、指令编辑、抠图与放大等工具，可直接导入 CivitAI 微调模型（safetensors/GGUF），全部计算在本地完成，不上传数据。提供 APK 下载与源码构建路径；仅支持骁龙平台，非骁龙芯片仅可用导入的 CPU/GPU 模型。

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

- ComfyUI 风格触控节点图，支持 QuickJS 插件节点
- 85 个对 stable-diffusion.cpp 与 ggml Hexagon 后端的补丁，支持 INT8 NPU 运行
- Wan 2.2 14B 视频模型通过流式读取存储在 12GB 手机上运行
- 本地 AUTOMATIC1111 兼容 API（/sdapi/v1/txt2img）供其他应用调用

## 适用场景

- 在手机上离线生成图像、视频和歌曲
- 在触屏上编排多检查点节点图工作流
- 把手机作为本地图像生成后端供其他应用调用

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-style image and video generation on an Android phone, running on the Snapdragon NPU.**
> L41: - **Offline and private**: nothing is uploaded, and an optional content filter (Settings, Results) holds back

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 262 --> 503
    line [282, 293, 302, 311, 319, 323, 328, 336, 339, 343, 355, 360, 365, 369, 378, 395, 410, 422, 434, 444, 448, 457, 463, 470, 479, 483]
```

2026-11-21 282 → 2026-12-20 483（+201）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `267a348cb11a` · [字段定义](../../DATASET.md)*
