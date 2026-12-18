# jegly/Box

⭐ 1,107 · Kotlin · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/jegly/Box) · [官网](https://jegly.xyz) · 个人维护

**Android 全离线端侧 AI 应用：文生图、语音、视觉、RAG 一体**

Google AI Edge Gallery 的安全加固分支，面向 Android 用户提供完全离线运行的端侧 AI 套件：设备端图像生成（Bonsai Image 4B、FLUX.2 klein、Z-Image Turbo、iris-3b Turbo）、语音模式、语音输入与多语言 TTS、视觉 AI、文档分析与问答、人脸识别、抠图/扩图、音乐生成、RAG 与 MCP 服务器支持。通过 LiteRT 与 llama.cpp 混合引擎运行，支持 Snapdragon/Tensor/MediaTek NPU 与 GPU 加速，内置 GGUF 模型导入、生物识别锁与加密聊天记录。以 APK 分发，支持主流 ROM 与无 Google 服务的自定义 ROM 版本。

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

- 端侧图像生成：iris-3b Turbo 768×768、13.7 GB，纯 GPU 运行不出设备
- llama.cpp 引擎支持与 GGUF 模型导入
- Snapdragon/Tensor/MediaTek NPU 与 Vulkan GPU 加速
- 生物识别锁、SQLCipher 加密聊天记录与 PQC ML-DSA-87 签名发布

## 适用场景

- 在无网络环境下在手机上运行文本/图像/语音模型
- 在 GrapheneOS 等无 Google 服务的自定义 ROM 上使用端侧 AI
- 为视障用户提供语音摄像头辅助（Box Assist）
- 手机端导入 GGUF 模型做本地推理

## 场景标签

`图像生成` `语音合成` `RAG` `人脸识别` · 领域:内容生成

## 证据(README 行号)

> L78: **Box is a security-hardened, feature rich fork of Google AI Edge Gallery — with on-device image generation (Bonsai
> L94: |v3.5.8|**🧠 New models: Qwen3-0.6B, Qwen3-1.7B, Qwen3-4B-Instruct-2507**|Three Alibaba Qwen3 text models (Apache-2.
> L100: |v3.5.6|**🎨 iris-3b Turbo — 768×768 image generation**|A fourth on-device image generator and the highest-resoluti

## 星数曲线

```mermaid
xychart-beta
    title "jegly/Box 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1017 --> 1110
    line [1024, 1031, 1036, 1039, 1049, 1050, 1053, 1054, 1055, 1059, 1072, 1074, 1076, 1077, 1078, 1082, 1085, 1088, 1092, 1095, 1098, 1101, 1103]
```

2026-11-19 1,024 → 2026-12-18 1,103（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3014c0877ba8` · [字段定义](../../DATASET.md)*
