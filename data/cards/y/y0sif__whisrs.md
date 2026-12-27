# y0sif/whisrs

⭐ 177 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/y0sif/whisrs) · [官网](https://y0sif.github.io/whisrs/) · 个人维护

**Linux 桌面语音工具：听写、朗读、会议转录与语音驱动 LLM 命令**

以 Rust 编写的后台守护进程加 CLI，按热键说话后文字以真实按键输入到光标处，支持 Wayland 与 X11（Hyprland、Sway、Niri、GNOME、KDE 等）。语音识别可选云端后端（Groq、Deepgram、OpenAI、OpenRouter）或本地离线运行 whisper.cpp、Parakeet、Cohere Transcribe。还提供选中文本朗读（TTS）、语音指令调用 LLM 重写文本、语音驱动编码 agent（Claude Code 等）以及带说话人标注与时间戳的会议转录。通过安装脚本、AUR、Cargo、Nix 或预编译包安装，MIT 许可。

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

- 按热键即说即输入，文字以真实按键形式出现在任意应用的键盘布局中
- 云端与完全离线双模式：Groq/Deepgram/OpenAI 或本地 whisper.cpp/Parakeet
- 语音驱动编码 agent（Claude Code、OpenCode、Codex、GitHub Copilot），回答通过 TTS 播报
- 会议转录生成带说话人与时间戳的 Markdown 记录，并提供只读 MCP 服务器供 agent 检索

## 适用场景

- 在 Wayland 桌面上按热键把语音转成文字输入任意应用
- 完全离线环境下的本地语音听写与朗读
- 用语音给编码 agent 下达任务并听语音回复
- 录制线上会议的麦克风与系统音频并生成带说话人的转录

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L14: **Voice for the Linux desktop: dictation, read-aloud, meeting transcription, voice-driven LLM commands and coding a
> L16: Speech-to-text for Wayland, X11, Hyprland, Sway, Niri, GNOME, and KDE. Press a hotkey, speak, and your words appear
> L136: whisrs is a background daemon and a CLI you bind to any hotkey, not a GUI app. It types real keystrokes in your ke

## 星数曲线

```mermaid
xychart-beta
    title "y0sif/whisrs 星数(近 16 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 158 --> 178
    line [159, 160, 161, 163, 165, 166, 168, 169, 170, 172, 173, 174, 175, 176, 177, 177]
```

2026-11-28 159 → 2026-12-27 177（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3c2b1955b6e4` · [字段定义](../../DATASET.md)*
