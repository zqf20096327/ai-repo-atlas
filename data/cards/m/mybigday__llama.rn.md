# mybigday/llama.rn

⭐ 1,095 · C · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mybigday/llama.rn) · 个人维护

**React Native 开发者在移动端本地运行 llama.cpp 推理的绑定库**

将 llama.cpp 以 React Native 绑定形式接入 iOS/Android 应用，在设备端执行 LLM 推理。API 参照 llama.cpp 的 server.cpp 设计，提供 completion、tokenize、embedding、rerank 等方法；支持 Metal（iOS）与 OpenCL/Hexagon NPU（Android）加速、多模态视觉/音频输入、语音转文本、实验性端侧 TTS、基于槽位的并行解码、Jinja 模板工具调用与 GBNF/JSON Schema 约束输出。v0.10 起要求 React Native New Architecture；默认下载预构建原生库，也可配置从源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iOS Metal 与 Android OpenCL/Hexagon NPU 端侧推理加速
- 多模态支持：图像/音频输入、ASR 转写与视频帧处理
- 基于槽位的并行解码，自动队列管理
- GBNF/JSON Schema 约束生成与通用工具调用

## 适用场景

- 在 iOS/Android 应用中离线运行 GGUF 模型对话
- 移动端实现图像理解与语音转文本功能
- 在手机上利用 GPU/NPU 加速本地推理
- React Native 应用中构建结构化输出的本地 LLM 功能

## 场景标签

`推理引擎` `多模态` `语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: React Native binding of llama.cpp - LLM inference in C/C++
> L19: > **Starting with v0.10**, `llama.rn` requires React Native's **New Architecture**.
> L304: llama.rn supports slot-based parallel request processing for concurrent completion requests, enabling multiple pro

## 星数曲线

```mermaid
xychart-beta
    title "mybigday/llama.rn 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1080 --> 1096
    line [1081, 1082, 1083, 1084, 1085, 1087, 1086, 1087, 1088, 1091, 1092, 1093, 1094, 1095, 1095]
```

2026-12-02 1,081 → 2026-12-31 1,095（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1fb171054a1f` · [字段定义](../../DATASET.md)*
