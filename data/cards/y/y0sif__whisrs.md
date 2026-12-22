# y0sif/whisrs

⭐ 175 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/y0sif/whisrs) · [官网](https://y0sif.github.io/whisrs/) · 个人维护

**Linux 桌面语音输入工具：热键听写、朗读与语音驱动命令**

用 Rust 编写的语音转文字守护进程与 CLI，热键说话后文字以真实按键输入到光标处。转录后端可选云端（Groq 默认、Deepgram、OpenAI、OpenRouter）或本地离线（whisper.cpp、Parakeet、Cohere Transcribe），支持 Vulkan/CUDA/HIP GPU 构建。附加功能：选中文本朗读、LLM 改写选区、语音驱动编码代理（Claude Code 等）、会议转录为带说话人标记的时间戳 Markdown。覆盖 Wayland 与 X11，GNOME/KDE Wayland 下无窗口跟踪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 热键听写以真实按键输入，支持 AltGr 与死键等键盘布局
- 云端与完全离线（whisper.cpp/Parakeet/Cohere Transcribe）双路径
- 语音驱动编码代理：给 Claude Code/OpenCode/Codex/Copilot 设热键并用 TTS 回答
- 会议转录生成带说话人名的时间戳 Markdown，并提供只读 MCP 服务器

## 适用场景

- 在 Wayland/X11 桌面按热键语音输入文字
- 完全离线的本地语音听写，音频不出本机
- 开会时录制麦克风与系统音频生成转录
- 用语音向编码代理下达任务并听取回复

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L14: **Voice for the Linux desktop: dictation, read-aloud, meeting transcription, voice-driven LLM commands and coding a
> L16: Speech-to-text for Wayland, X11, Hyprland, Sway, Niri, GNOME, and KDE. Press a hotkey, speak, and your words appear

## 星数曲线

```mermaid
xychart-beta
    title "y0sif/whisrs 星数(近 15 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 157 --> 176
    line [158, 159, 160, 161, 163, 165, 166, 168, 169, 170, 172, 173, 174, 175, 175]
```

2026-11-23 158 → 2026-12-22 175（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b23a8e8eaebe` · [字段定义](../../DATASET.md)*
