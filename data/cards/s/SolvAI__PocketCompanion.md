# SolvAI/PocketCompanion

⭐ 5 · C++ · NOASSERTION · 推送 2026-11-19 · [GitHub](https://github.com/SolvAI/PocketCompanion) · [官网](https://solvai.github.io/PocketCompanion/) · 组织维护

**安卓离线 AI 数字人伴侣：语音/文字/照片对话，全程本地运行**

Android 端的离线 AI 伴侣应用：LLM（Gemma 4 E2B，经 llama.cpp 本地推理）、流式语音识别（Nemotron + sherpa-onnx）、Kokoro 语音合成与 Duix 数字人口型渲染全部在手机 CPU 上运行，无后端、无账号、无遥测，模型一次性下载约 5 GB 后可完全离线使用。提供 11 个数字人形象、14 种口音语音，支持通过设置修改系统提示词定制性格；源码以 Kotlin 构建，依赖 JDK 17 与 Android SDK/NDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 对话，首句流式延迟约 0.3-1.3 秒，CPU 运行无需 GPU/NPU
- 语音、文字、照片三种输入方式，支持视觉理解
- 11 个 Duix 数字人形象与 Kokoro 14 种口音语音，唇形随语音同步
- 无后端无账号，模型下载后可飞行模式使用

## 适用场景

- 想要一款不上传对话数据的离线 AI 语音伴侣
- 在无法联网的环境下与数字人对话
- 通过修改系统提示词定制伴侣的性格与话题

## 场景标签

`聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L6:  A lip-synced, talking AI companion you chat with by voice, text or photo, running 100% on your phone.
> L27: Everything (the language model, speech recognition, the voice and the avatar) runs locally on your
> L33: - **Local LLM.** Gemma 4 E2B (abliterated, Q4_K_M) through llama.cpp. Her reply starts streaming in about half a se

## 星数曲线

```mermaid
xychart-beta
    title "SolvAI/PocketCompanion 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-19 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ae8ab288f0be` · [字段定义](../../DATASET.md)*
