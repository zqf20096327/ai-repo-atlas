# APUS-AI-Lab/APUS-Reflex-Dive

⭐ 10 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/APUS-AI-Lab/APUS-Reflex-Dive) · 组织维护 · 中文 README

**macOS 后台窗口监控与语音桌面任务 copilot**

面向 Apple Silicon 的 macOS 菜单栏应用与 CLI：通过 ScreenCaptureKit、辅助功能树与 Apple Vision OCR 感知窗口，支持本地 MLX/Ollama 与 5 种云端决策协议驱动单窗口任务执行，内置后台监控、弹窗清理、视觉定位、课件捕获、语音与单窗口操作 6 个场景，带安全拦截与结果复验。提供 .dmg/.pkg 安装包或源码安装 CLI；本地构建需 macOS 14+、Xcode/swiftc 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ScreenCaptureKit + AX 树 + Apple Vision OCR 的单窗口感知
- 本地离线（MLX / Ollama qwen2.5vl、llama3.2-vision）与 5 种云端决策协议可选
- rdive watch 后台监控并在静止帧时跳过模型调用
- 本地 Whisper 语音转写与硬性敏感操作拦截

## 适用场景

- 后台静默监控补货、票务、CI 构建并收到通知
- 自动关闭 Cookie 弹窗与促销横幅但拦截订阅/付费按钮
- 网课或会议中后台捕获幻灯片并 OCR 归档
- 用自然语言在指定窗口内完成查找、点击、输入类操作

## 场景标签

`GUI 自动化` `语音识别` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L35: - **Single-window perception** combines ScreenCaptureKit, the macOS accessibility tree and Apple Vision OCR. Contin
> L40:  - **Local Offline**: **Apple Silicon MLX** (`mlx-vlm` in-process or local HTTP) & **Local Ollama** (`qwen2.5vl` / 
> L41:  - **5 Cloud Decision Protocols**: **APUS-Reflex** (`/v1/systemone`), **TypeSafe AI Jev**, **Google Gemini Decision

## 星数曲线

```mermaid
xychart-beta
    title "APUS-AI-Lab/APUS-Reflex-Dive 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 7 --> 11
    line [8, 9, 10, 10]
```

2026-12-21 8 → 2026-12-26 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `d439cc127149` · [字段定义](../../DATASET.md)*
