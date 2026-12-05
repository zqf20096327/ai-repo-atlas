# y0sif/whisrs

⭐ 165 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/y0sif/whisrs) · [官网](https://y0sif.github.io/whisrs/) · 个人维护

**Linux 桌面语音工具：按键说话即输入，可云端或离线**

用 Rust 编写的 Linux 桌面语音后台守护进程与 CLI：按热键口述后文字以真实按键形式输入光标处；支持 Wayland 与 X11（Hyprland、Sway、Niri、GNOME、KDE）。功能覆盖听写、选中文本朗读（TTS）、LLM 改写指令、给 Claude Code/OpenCode/Codex/Copilot 等 coding agent 的语音入口，以及把麦克风与系统音频转成带时间戳与说话人标注的会议记录。语音识别后端可选 Groq/Deepgram/OpenAI/OpenRouter 云服务或本地 whisper.cpp 完全离线运行。安装提供安装脚本、AUR、cargo、Nix 与预编译 tarball，MIT 许可。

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

- 听写以真实键盘按键输入，支持各键盘布局（含 AltGr 与死键）
- whisper.cpp 本地离线运行，可经 Vulkan/CUDA/HIP 移到 GPU
- 语音驱动 LLM 改写与 coding agent 语音入口（可配热键与浮窗）
- 会议录音生成带时间戳、说话人名的 Markdown 记录，并提供 MCP 只读服务器

## 适用场景

- 在任意应用里按键说话完成文字输入
- 完全离线环境下做语音听写与转录
- 用语音给 coding agent 下达任务并听其口头回复
- 录制会议并生成带说话人名的文字记录

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L14: **Voice for the Linux desktop: dictation, read-aloud, meeting transcription, voice-driven LLM commands and coding a
> L16: Speech-to-text for Wayland, X11, Hyprland, Sway, Niri, GNOME, and KDE. Press a hotkey, speak, and your words appear

## 星数曲线

```mermaid
xychart-beta
    title "y0sif/whisrs 星数(近 18 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 139 --> 167
    line [145, 141, 149, 150, 151, 152, 153, 154, 155, 156, 157, 158, 159, 160, 161, 163, 165, 165]
```

2026-11-02 145 → 2026-12-05 165（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f85cf6d177f3` · [字段定义](../../DATASET.md)*
