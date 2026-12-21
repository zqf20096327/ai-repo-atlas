# AbrahamPaulJ/nightmare-mobile

⭐ 491 · Kotlin · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · 个人维护

**安卓端 ComfyUI 式节点图：手机 NPU 本地生成图像/视频/音乐**

面向 Android 手机的本地生成应用：以触控优化的节点图（ComfyUI 风格）组织文本生图、图生图、视频与音乐生成，模型在 Snapdragon Hexagon NPU 上运行，支持 INT8 模式与 16 位模式，无服务器、无账号、不上传数据。内置 inpaint/outpaint、ControlNet、LoRA、IP-Adapter、ADetailer、RMBG 等工具，可导入 CivitAI/Hugging Face 的 safetensors 与 GGUF 微调模型；提供 AUTOMATIC1111 兼容的本地 API 供其他应用调用。要求 Android 12 以上及 Snapdragon NPU 芯片；非 Snapdragon 设备仅支持导入的 MNN/CPU 模型。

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

- ComfyUI 风格节点图，专为触控设计，并带一步 Default 视图
- 21 个文生图模型在 Galaxy S25 Ultra 上有实测时长（SD 1.5 约 3-7 秒）
- Wan 2.2 14B 双专家从存储流式加载，可在 12 GB 手机上运行
- 对 stable-diffusion.cpp 与 ggml Hexagon 后端的 85 个补丁开源在 backend-patches/

## 适用场景

- 在手机上离线生成图像、视频与音乐，数据不出设备
- 把手机作为其他应用的本地生图后端（A1111 兼容 API）
- 在手机上直接导入并运行自己的 CivitAI 微调模型

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-style image and video generation on an Android phone, running on the Snapdragon NPU.**
> L5: touch. No server, no account, no cloud.
> L41: - **Offline and private**: nothing is uploaded, and an optional content filter (Settings, Results) holds back

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 274 --> 510
    line [293, 302, 311, 319, 323, 328, 336, 339, 343, 355, 360, 365, 369, 378, 395, 410, 422, 434, 444, 448, 457, 463, 470, 479, 483, 491]
```

2026-11-22 293 → 2026-12-21 491（+198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `91fb0312e1b2` · [字段定义](../../DATASET.md)*
