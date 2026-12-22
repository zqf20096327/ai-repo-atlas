# Valen-Team/open-skydive

⭐ 557 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Valen-Team/open-skydive) · [官网](https://valen-team.github.io/open-skydive/) · 组织维护 · 中文 README

**语音/文字指挥桌面操作的开源跨平台 agent，逐步人工审批**

基于 Electron 的跨平台桌面控制应用（macOS/Windows/Linux X11），用户以语音或文字下达指令，应用用视觉模型定位目标并以蓝色指针显示，点击前可人工审批。本地 ASR 支持 Sherpa-ONNX Zipformer 中英文离线转写，可选 Whisper Base 多语言包；支持 Smart/Dual 等审批模式、Esc 中断、鼠标接管，并可接入 OpenAI、DeepSeek、Gemini、Claude、Ollama 等模型。提供安装包、安装脚本、Homebrew cask 与源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语音识别：134 MB Sherpa-ONNX 离线中英文转写随安装包捆绑
- Dual 模式：自动点击需在未标注截图上独立位置匹配且低风险才执行
- Esc 中断/双击退出/移动鼠标接管等随时人工控制机制
- 多模型接入：OpenAI、DeepSeek、Gemini、Claude、OpenRouter、NVIDIA NIM、本地 Ollama/LM Studio、自定义端点

## 适用场景

- 用语音指挥浏览器/桌面完成设置修改等操作
- 需要逐步审批、防止误点击的桌面自动化
- 无 API key 离线练习画布中体验桌面 agent 流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Steer your real desktop by voice or text, with human control at every critical step. Local speech recognition, blue
> L21: 1. **Speak or type.** The `134 MB` Apache-2.0 Sherpa-ONNX Zipformer pack transcribes English and Mandarin locally (
> L68: |Connection|Availability|Requirements|Where screenshots and audio go|Dual verifier and cost notes|

## 星数曲线

```mermaid
xychart-beta
    title "Valen-Team/open-skydive 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 45 --> 603
    line [91, 273, 370, 418, 468, 557]
```

2026-12-17 91 → 2026-12-22 557（+466）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `d0faa3e3d4e8` · [字段定义](../../DATASET.md)*
