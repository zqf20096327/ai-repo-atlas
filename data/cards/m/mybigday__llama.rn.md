# mybigday/llama.rn

⭐ 1,085 · C · MIT · 推送 2026-12-06 · [GitHub](https://github.com/mybigday/llama.rn) · 个人维护

**给 React Native 开发者的 llama.cpp 绑定，实现移动端本地 LLM 推理**

llama.cpp 的 React Native 绑定库，将 C/C++ LLM 推理接入 iOS/Android 应用。关键机制：postinstall 阶段按 SHA-256 校验下载预编译的 iOS xcframework 与 Android jniLibs 原生库，也可源码编译；v0.10 起要求 React Native New Architecture。API 仿照 llama.cpp server.cpp 设计，提供 completion、tokenize、embedding、rerank 等方法；模型需自备 GGUF 格式（可从 HuggingFace 搜索）。支持 Metal（iOS）与 Hexagon NPU/OpenCL（Android）加速，含实验性 TTS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iOS Metal 与 Android Hexagon NPU（实验性）/OpenCL 端侧推理加速
- 多模态支持：经 mmproj projector 处理图像（JPEG/PNG 等）、音频（WAV/MP3）与平台解码的视频
- 通用工具调用（基于 minja/Jinja 模板与 chat.cpp）与 GBNF/JSON Schema 语法约束输出
- slot 并行解码与 MTP 投机解码（draft-simple 经典草稿模型对）

## 适用场景

- 在 React Native 应用中离线运行本地 GGUF 大模型
- 开发端侧图文/语音理解的多模态应用
- 为移动应用构建带结构化输出与工具调用的本地 AI 功能
- 在手机上用并行 slot 同时处理多个推理请求

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L7: React Native binding of llama.cpp - LLM inference in C/C++
> L11: - **GPU/NPU Acceleration**: Metal (iOS), Hexagon NPU (Android, Experimental) for on-device inference
> L19: > **Starting with v0.10**, `llama.rn` requires React Native's **New Architecture**.

## 星数曲线

```mermaid
xychart-beta
    title "mybigday/llama.rn 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1059 --> 1087
    line [1061, 1069, 1072, 1073, 1074, 1073, 1074, 1075, 1076, 1077, 1078, 1080, 1081, 1082, 1083, 1084, 1085, 1085]
```

2026-11-07 1,061 → 2026-12-07 1,085（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5766b4ba1ad9` · [字段定义](../../DATASET.md)*
