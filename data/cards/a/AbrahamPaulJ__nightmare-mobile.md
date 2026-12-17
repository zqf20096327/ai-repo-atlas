# AbrahamPaulJ/nightmare-mobile

⭐ 470 · Kotlin · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · 个人维护

**安卓端 ComfyUI 式节点图应用：本地生成图像/视频/音乐**

面向安卓手机用户的生成式应用：以 ComfyUI 风格的节点图（支持触控与一键 Default 视图）在骁龙 Hexagon NPU 上运行文本生图、图生图、内绘/外绘、视频与音乐生成。基于 Local Dream 的 C++ 推理服务器分叉，包含对 stable-diffusion.cpp 与 ggml Hexagon 后端的 85 个补丁，支持 CivitAI/Hugging Face 内置下载 LoRA 与 .safetensors/GGUF 模型导入。需 Android 12+ 与骁龙 NPU 芯片，模型不随 APK 打包而按需下载；无骁龙芯片时可用 MNN/CPU 模型有限运行。许可为 CC BY-NC 4.0。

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

- 触控节点图 + 一键 Default 视图，结果可还原为生成流程
- Wan 2.2 14B 双专家从存储流式加载，12 GB 手机可运行
- 本地 AUTOMATIC1111 /sdapi/v1/txt2img API，可被其他应用调用
- NPU 故障定位：逐部件移回 CPU 渲染以识别出错部件

## 适用场景

- 在手机上离线生成图像、视频与歌曲
- 在手机上跑 ComfyUI 式的节点工作流
- 把手机当作其他应用的本地图像生成后端
- 在手机上导入并试用 CivitAI 微调模型与 LoRA

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-style image and video generation on an Android phone, running on the Snapdragon NPU.**
> L31: - **A real node graph, made for fingers**: ComfyUI's nodes and wires, with a one-step Default view when you just
> L76: Android 12 or newer and a Snapdragon with a Hexagon NPU. Models are not in the APK: each one downloads when you

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 227 --> 484
    line [248, 263, 277, 282, 293, 302, 311, 319, 323, 328, 336, 339, 343, 355, 360, 365, 369, 378, 395, 410, 422, 434, 444, 448, 457, 463]
```

2026-11-18 248 → 2026-12-17 463（+215）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `f19dae17d3fa` · [字段定义](../../DATASET.md)*
