# Devanshupardeshi/DeVA

⭐ 11 · Kotlin · NOASSERTION · 推送 2026-02-07 · [GitHub](https://github.com/Devanshupardeshi/DeVA) · 个人维护

**Android 无障碍自动化语音助手：语音操控任意手机应用**

面向 Android 用户的语音代理，通过 Accessibility 服务读取屏幕 UI 层级，将语音指令交给 Gemini 进行推理与多步任务规划，再以模拟点击、滑动、输入的方式代为操作任意应用。核心组件包括对话服务、多步任务执行服务、STT/TTS 协调器与 Porcupine 唤醒词检测，需自行配置 Gemini API key 并授予无障碍、麦克风与悬浮窗权限，从源码经 Android Studio 构建安装。许可为个人使用许可，商业用途需另行授权。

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

- 基于 Accessibility API 的视觉 UI 自动化，可操作任意应用
- 多 Agent 架构：对话、任务执行、屏幕读取、语音、Gemini 推理分离
- Porcupine 唤醒词检测与 Google Cloud TTS 语音合成
- 屏幕内容分析与上下文摘要（Vision 能力）

## 适用场景

- 发消息、打电话、设闹钟等日常操作的免手动语音执行
- 在 Spotify/YouTube/TikTok 等应用内用语音播放内容
- 语音导航与地图搜索
- 对视力或操作不便用户辅助使用手机

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: **DeVA (Device Virtual Assistant)** is a revolutionary AI-powered Android assistant that doesn't just respond to yo
> L54: DeVA sees your screen through accessibility services, understands the context of UI elements, and performs actions 
> L78: │            Gemini-powered reasoning & planning              │

## 星数曲线

```mermaid
xychart-beta
    title "Devanshupardeshi/DeVA 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-03 10 → 2026-12-09 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1b73510362a0` · [字段定义](../../DATASET.md)*
