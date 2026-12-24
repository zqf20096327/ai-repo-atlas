# AbrahamPaulJ/nightmare-mobile

⭐ 522 · Kotlin · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · 个人维护

**安卓端侧图像/视频/音乐生成的节点图应用，跑在骁龙 NPU**

Android 应用，提供 ComfyUI 风格的节点图界面，在手机 Snapdragon Hexagon NPU 上运行文本到图像、视频与音乐生成模型，覆盖 FLUX.2、Z-Image、Qwen Image、SDXL、Wan 2.2 等 50 余个模型，支持 inpaint/outpaint、ControlNet、IP-Adapter、LoRA、ADetailer 修脸与放大等编辑工具。无服务器、无账号、无云端，全部计算离线在本机完成；模型不打包进 APK，按需下载。底层基于 Local Dream 的 NPU 服务器与 stable-diffusion.cpp 分支，附 180 余个补丁；提供 APK 下载，也可从源码构建。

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

- ComfyUI 风格触控节点图，附一键 Default 视图
- NPU INT8 推理：INT8 下 MOSS-Image、FLUX.2 Klein 等在 8 Gen 3/8 Elite 默认启用
- 支持 Wan 2.2 14B 视频模型在 12 GB 内存手机上以存储流式加载运行
- 本地 API 兼容 AUTOMATIC1111 的 /sdapi/v1/txt2img，可供其他应用调用

## 适用场景

- 在手机上离线生成图像、视频和音乐，不上传任何数据
- 用触控节点图编排多个模型与 LoRA/ControlNet 的工作流
- 把手机作为本地图像生成器，通过本地 API 供其他应用调用
- 直接导入 CivitAI 上的 .safetensors/GGUF 微调模型使用

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-style image and video generation on an Android phone, running on the Snapdragon NPU.**
> L5: touch. No server, no account, no cloud.
> L36: - **Offline and private**: nothing is uploaded, and an optional content filter (Settings, Results) holds back

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 291 --> 534
    line [311, 319, 323, 328, 336, 339, 343, 355, 360, 365, 369, 378, 395, 410, 422, 434, 444, 448, 457, 463, 470, 479, 483, 491, 497, 506, 514]
```

2026-11-25 311 → 2026-12-24 514（+203）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `879723144454` · [字段定义](../../DATASET.md)*
