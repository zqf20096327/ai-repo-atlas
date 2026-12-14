# AbrahamPaulJ/nightmare-mobile

⭐ 444 · Kotlin · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · 个人维护

**安卓端 NPU 上运行 ComfyUI 式图/视频/音乐生成应用**

面向 Android 手机的本地生成应用：以适配触控的节点图（ComfyUI 风格）组织图像、视频与音乐生成流程，在 Snapdragon Hexagon NPU 上运行 21 个以上模型（SD 1.5/SDXL、FLUX 系、Qwen Image、Wan 2.2 视频、ACE-Step 音乐等），无需服务器或账号。支持 inpaint/outpaint、ControlNet、LoRA、IP-Adapter、 civitai/HF 内置下载。要求 Android 12+ 与骁龙 Hexagon NPU，非骁龙芯片仅支持部分 GPU/CPU 模型；APK 不含模型，按需下载。许可为 CC BY-NC 4.0。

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

- 触控节点图 + 一键 Default 视图，结果可还原为生成流程
- Wan 2.2 14B 双专家从存储流式读取，可在 12GB 手机运行
- 可直接导入 CivitAI 的 .safetensors/GGUF 微调模型，含 LoRA/ControlNet/IP-Adapter
- 本地 API 兼容 AUTOMATIC1111 /sdapi/v1/txt2img

## 适用场景

- 在手机上离线生成图片、视频和歌曲
- 用节点图编排多模型图像工作流
- 把手机当作其他应用的本地图像生成后端

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-style image and video generation on an Android phone, running on the Snapdragon NPU.**
> L30: - **A real node graph, made for fingers**: ComfyUI's nodes and wires, with a one-step Default view when you just
> L66: - **LoRA, ControlNet and IP-Adapter chosen per render** on SD 1.5 and SDXL, on an NPU whose models are compiled

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 217 --> 464
    line [237, 241, 248, 263, 277, 282, 293, 302, 311, 319, 323, 328, 336, 339, 343, 355, 360, 365, 369, 378, 395, 410, 422, 434, 444]
```

2026-11-15 237 → 2026-12-14 444（+207）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `aa7ae3819314` · [字段定义](../../DATASET.md)*
