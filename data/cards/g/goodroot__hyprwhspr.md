# goodroot/hyprwhspr

⭐ 1,304 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/goodroot/hyprwhspr) · [官网](https://hyprwhspr.com) · 个人维护

**Linux 全系统语音听写工具：本地语音转文字并粘贴到任意应用**

面向 Linux 桌面的系统级语音转文字工具，覆盖 Wayland 与 X11。用户按快捷键录音，转录文本自动粘贴到焦点应用。支持 Cohere Transcribe、Parakeet、Whisper、Qwen3-ASR 等本地模型（可离线运行），也可配置 REST/WebSocket 云端后端；提供五种录音模式、翻译为英语、文件转录、词表定制、按应用自动提交等功能。通过 AUR、安装脚本、git clone 或 Nix 安装，需 Python 3.11-3.15 与剪贴板/按键注入工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 5 种本地 ASR 模型与云端 REST/WebSocket 后端，本地转录不联网
- 模型常驻内存、可手动或空闲时卸载以释放 GPU 显存
- 系统级听写：转录文本粘贴到焦点应用，支持按应用规则
- CLI 覆盖安装修复、模型下载/卸载、文件转录与服务管理

## 适用场景

- 在任意 Linux 应用中用快捷键语音输入文字
- 离线环境下进行本地语音转录
- 批量转录 WAV/MP3 音频文件
- 将语音通过自定义脚本管道处理

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Native speech-to-text for Linux - System-wide dictation on Wayland and X11
> L16: - **Offline and private** — Local transcription stays on your machine. Cloud is optional.
> L17: - **Local models** — Cohere Transcribe, Parakeet TDT V3, Orukeet, Whisper and Qwen3-ASR.

## 星数曲线

```mermaid
xychart-beta
    title "goodroot/hyprwhspr 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 1281 --> 1305
    line [1283, 1284, 1286, 1287, 1288, 1289, 1288, 1290, 1292, 1293, 1294, 1293, 1298, 1299, 1298, 1303]
```

2026-11-18 1,283 → 2026-12-17 1,303（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `f082ce62428b` · [字段定义](../../DATASET.md)*
