# y0sif/whisrs

⭐ 173 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/y0sif/whisrs) · [官网](https://y0sif.github.io/whisrs/) · 个人维护

**Linux 桌面语音工具：听写、朗读、会议转录与语音驱动 LLM 命令**

以 Rust 编写的语音转文字守护进程与 CLI，绑定热键后按住说话，文字以真实按键输入到光标处，支持 Wayland 与 X11（Hyprland、Sway、Niri、GNOME、KDE 等）。转录后端可选云端（Groq、Deepgram、OpenAI、OpenRouter）或本地离线（whisper.cpp、Parakeet、Cohere Transcribe），支持 CPU/GPU 构建。功能含流式/批量听写、选中文本朗读、语音+LLM 改写、语音驱动编码代理、会议转录生成带说话人时间戳的 Markdown 记录及只读 MCP 服务器。非 GUI 应用，需 C++ 工具链、clang、cmake 从源码编译。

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

- 云/离线双路径转录后端，离线模式无 API key 且音频不出本机
- 语音驱动编码代理（Claude Code、OpenCode、Codex、GitHub Copilot）并以 TTS 口头回复
- 会议转录：麦克风+系统音频合并为带说话人的时间戳 Markdown 记录
- MIT 许可，提供安装脚本、AUR、Cargo、Nix 与预编译 tarball

## 适用场景

- 在 Hyprland/Wayland 下用热键随时口述输入文字
- 完全离线的本地语音听写
- 录会议并用 AI 总结成带说话人的转录稿
- 用语音给 Claude Code 下指令

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L14: **Voice for the Linux desktop: dictation, read-aloud, meeting transcription, voice-driven LLM commands and coding a
> L16: Speech-to-text for Wayland, X11, Hyprland, Sway, Niri, GNOME, and KDE. Press a hotkey, speak, and your words appear
> L18: Other hotkeys read selected text aloud, rewrite it with an LLM, or hand a task to a coding agent (Claude Code, Open

## 星数曲线

```mermaid
xychart-beta
    title "y0sif/whisrs 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 155 --> 174
    line [156, 157, 158, 159, 160, 161, 163, 165, 166, 168, 169, 170, 172, 173]
```

2026-11-19 156 → 2026-12-18 173（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6ff87a0c5eae` · [字段定义](../../DATASET.md)*
