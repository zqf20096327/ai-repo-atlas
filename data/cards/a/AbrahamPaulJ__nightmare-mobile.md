# AbrahamPaulJ/nightmare-mobile

⭐ 550 · Kotlin · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · [官网](https://abrahampaulj.github.io/nightmare-mobile/) · 个人维护

**在手机端离线生成 AI 图像、视频和音乐的 Android 应用**

面向 Android 用户的应用：模型下载一次后即可离线运行，无服务器、无账号、无云端上传。以 ComfyUI 风格的触控节点图组织生成流程，基于高通骁龙 Hexagon NPU 运行文本生图、图生图、局部重绘、视频与音乐生成模型，含 50 多个模型（FLUX.2 Klein、SDXL、Wan 2.2、ACE-Step 等）。支持导入 CivitAI/Hugging Face 的 safetensors 与 GGUF 微调权重，提供本地 AUTOMATIC1111 兼容 API。要求 Android 12+ 且需骁龙 NPU 芯片；无骁龙芯片时仅支持部分 SDXL 功能。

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

- ComfyUI 风格触控节点图，模型下载一次后完全离线运行
- 在骁龙 Hexagon NPU 上运行 50 多个图像/视频/音乐模型
- 支持 CivitAI 与 Hugging Face 的 safetensors/GGUF 微调直接导入
- 本地 API 兼容 AUTOMATIC1111 /sdapi/v1/txt2img 接口

## 适用场景

- 在没有网络的手机上离线生成 AI 图像和视频
- 用节点图自由组合模型搭建个人生成流程
- 在手机上直接下载和运行 CivitAI 社区微调模型

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A free Android app that makes AI pictures, video and music on the phone itself.** Download a model once, then it
> L4: works offline: no server, no account, no cloud. ComfyUI-style nodes made for touch, running on the Snapdragon NPU, w
> L27: - **A real node graph, made for fingers**: ComfyUI's nodes and wires, with a one-step Default view when you just

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 315 --> 571
    line [336, 339, 343, 355, 360, 365, 369, 378, 395, 410, 422, 434, 444, 448, 457, 463, 470, 479, 483, 491, 497, 506, 514, 522, 528, 537, 550]
```

2026-11-29 336 → 2026-12-28 550（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `deb19dacf3b9` · [字段定义](../../DATASET.md)*
