# jegly/Box

⭐ 1,078 · Kotlin · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/jegly/Box) · [官网](https://jegly.xyz) · 个人维护

**Android 全离线端侧 AI 应用套件（Google AI Edge Gallery 分叉）**

面向 Android 用户的完全离线端侧 AI 套件，为 Google AI Edge Gallery 的分叉，自称较上游多出 50+ 功能。功能覆盖端侧图像生成、Box Assist 视障语音辅助、图像放大、人脸识别、照片擦除/修补、音乐与声音生成、语音对话、文档分析与问答、视觉 AI、RAG、MCP 服务器支持、加密聊天记录与生物识别锁等。引擎基于 llama.cpp、stable-diffusion.cpp、whisper.cpp 与 LiteRT，支持 GGUF 模型导入及 Snapdragon/Tensor/MediaTek NPU 与 GPU 加速；通过 APK 或 Obtainium 安装，提供 Main 与 custom-rom-support 两个版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 llama.cpp / LiteRT 的全离线端侧推理，支持 GGUF 模型导入
- 端侧扩散模型图像生成（Bonsai Image 4B、FLUX.2 klein、iris-3b Turbo 等）
- Snapdragon/Tensor/MediaTek NPU 与 Vulkan GPU 加速
- Box Assist：面向视障与低视力用户的语音相机辅助

## 适用场景

- 在无网络或去 Google 化 ROM 的手机上运行本地 AI 模型
- 端侧生成图像、放大照片、擦除背景与修补图片
- 视障用户通过语音获得相机画面辅助
- 本地加密存储聊天记录并需生物识别锁保护隐私

## 场景标签

`图像生成` `人脸识别` `RAG` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L78: **Box is a security-hardened, feature rich fork of Google AI Edge Gallery — with on-device image generation (Bonsai
> L41: Download Box v3.5.8 APK
> L59: |**Main**|Stock Android (Pixel, Samsung, etc.)|

## 星数曲线

```mermaid
xychart-beta
    title "jegly/Box 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 988 --> 1086
    line [996, 1000, 1004, 1008, 1011, 1015, 1023, 1024, 1031, 1036, 1039, 1049, 1050, 1053, 1054, 1055, 1059, 1072, 1074, 1076, 1077, 1078, 1078]
```

2026-11-08 996 → 2026-12-08 1,078（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `164fef7ef031` · [字段定义](../../DATASET.md)*
