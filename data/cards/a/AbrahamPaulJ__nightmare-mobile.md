# AbrahamPaulJ/nightmare-mobile

⭐ 339 · Kotlin · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/AbrahamPaulJ/nightmare-mobile) · 组织维护

**安卓手机上离线运行的节点式扩散模型图像/视频生成应用**

面向 Android 的本地扩散模型生成应用，以类 ComfyUI 的节点图组织图像与视频生成流程，支持文生图、图生图、局部重绘、外扩、ControlNet、LoRA、IP-Adapter 等，主要在骁龙 Hexagon NPU 上运行 20 余个模型（SD1.5、SDXL、FLUX、Wan 2.2 视频等），模型不经 APK 打包而按需下载。完全离线，无服务器与账号；构建需 JDK 17、Android SDK 35，NPU 后端为仓库外原生二进制，许可证为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类 ComfyUI 触屏节点图，结果可重新展开为生成流程
- Wan 2.2 14B 通过从存储流式加载双专家运行于 12 GB 内存手机
- CivitAI/Hugging Face 的 .safetensors/GGUF 微调可直接导入无需转换
- 本地 API 兼容 AUTOMATIC1111 /sdapi/v1/txt2img

## 适用场景

- 在安卓手机上完全离线生成图像与短视频
- 触屏编排节点式扩散模型工作流
- 直接运行自己的 CivitAI 微调模型与 LoRA

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-style image and video generation on an Android phone, running on the Snapdragon NPU.**
> L5: touch. No server, no account, no cloud.
> L23: - **A real node graph, made for fingers**: ComfyUI's nodes and wires, with a one-step Default view when you just

## 星数曲线

```mermaid
xychart-beta
    title "AbrahamPaulJ/nightmare-mobile 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 93 --> 361
    line [140, 145, 150, 164, 168, 115, 204, 214, 217, 224, 229, 233, 237, 241, 248, 263, 277, 282, 293, 302, 311, 319, 323, 328, 336, 339, 339]
```

2026-10-29 140 → 2026-12-01 339（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `645e0180b018` · [字段定义](../../DATASET.md)*
