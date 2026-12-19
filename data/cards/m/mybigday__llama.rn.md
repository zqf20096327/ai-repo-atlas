# mybigday/llama.rn

⭐ 1,091 · C · MIT · 推送 2026-12-18 · [GitHub](https://github.com/mybigday/llama.rn) · 组织维护

**React Native 开发者在移动端运行 llama.cpp 推理的绑定库**

为 React Native 应用提供 llama.cpp 的原生绑定，使 LLM 推理在 iOS/Android 设备本地运行。API 参照 llama.cpp server.cpp 设计，提供 completion、tokenize、embedding、rerank 等方法；支持 Metal（iOS）与 Hexagon NPU/OpenCL（Android）加速、通过 mmproj 集成的视觉/音频/视频多模态输入、基于 codec.cpp 的端侧 TTS、Jinja 模板工具调用、GBNF/JSON Schema 约束生成、槽位式并行解码，以及 MTP 与 draft-simple 投机解码。默认下载预构建原生库，也可从源码构建；v0.10 起要求 React Native New Architecture。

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

- iOS Metal 加速与 Android OpenCL/Hexagon NPU（实验性）端侧推理
- 视觉/音频/视频多模态支持（mmproj projector 集成）
- GBNF 与 JSON Schema 约束输出、Jinja 模板通用工具调用
- 槽位式并行解码与 MTP/draft-simple 投机解码

## 适用场景

- 在 iOS/Android App 中离线运行 GGUF 格式的 LLM
- 移动端构建支持图片/音频输入的多模态对话应用
- 需要模型输出结构化 JSON 的端侧功能开发
- 端侧 TTS 与参考音频声音克隆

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
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1072 --> 1092
    line [1073, 1074, 1075, 1076, 1077, 1078, 1080, 1081, 1082, 1083, 1084, 1085, 1087, 1086, 1087, 1088, 1091, 1091]
```

2026-11-20 1,073 → 2026-12-19 1,091（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `6cf4f037d5cf` · [字段定义](../../DATASET.md)*
