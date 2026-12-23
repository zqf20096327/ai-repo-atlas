# jegly/Box

⭐ 1,120 · Kotlin · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/jegly/Box) · [官网](https://jegly.xyz) · 个人维护

**Android 离线端侧 AI 套件，多模态生成与隐私保护**

Box 是 Google AI Edge Gallery 的一个功能分支，定位为完全离线、端侧运行的 Android AI 套件。集成 llama.cpp、stable-diffusion.cpp、whisper.cpp 与 LiteRT 引擎，支持 GGUF 模型导入与 Vulkan GPU 加速，提供文本聊天、图像生成、语音识别、文档分析、RAG 与 MCP 服务器连接。含生物识别锁、SQLCipher 加密聊天记录等安全特性。通过 APK 或 Obtainium 安装，需较高内存设备运行大模型；从上游分叉后已独立演进 50 余项功能。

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

- 集成 llama.cpp / stable-diffusion.cpp / whisper.cpp / LiteRT 混合引擎
- GGUF 模型导入与 Vulkan / NPU（Snapdragon、Tensor、MediaTek）加速
- 支持 MCP 服务器与 RAG、视觉 AI、语音对话、图像生成
- 生物识别锁与 SQLCipher 加密聊天记录的安全加固

## 适用场景

- 无网络环境下在手机端运行多模态 AI 模型
- 在设备本地生成图像、转录语音、分析文档
- 面向视力障碍用户的语音相机辅助功能

## 场景标签

`图像生成` `语音识别` `RAG` `多模态` · 领域:内容生成

## 证据(README 行号)

> L78: **Box is a security-hardened, feature rich fork of Google AI Edge Gallery — with on-device image generation (Bonsai
> L94: |v3.5.8|**🧠 New models: Qwen3-0.6B, Qwen3-1.7B, Qwen3-4B-Instruct-2507**|Three Alibaba Qwen3 text models (Apache-2.
> L100: |v3.5.6|**🎨 iris-3b Turbo — 768×768 image generation**|A fourth on-device image generator and the highest-resoluti

## 星数曲线

```mermaid
xychart-beta
    title "jegly/Box 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1028 --> 1128
    line [1036, 1039, 1049, 1050, 1053, 1054, 1055, 1059, 1072, 1074, 1076, 1077, 1078, 1082, 1085, 1088, 1092, 1095, 1098, 1101, 1103, 1107, 1111, 1113, 1117, 1120]
```

2026-11-24 1,036 → 2026-12-23 1,120（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b9793d38b9d2` · [字段定义](../../DATASET.md)*
