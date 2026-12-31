# y0sif/whisrs

⭐ 185 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/y0sif/whisrs) · [官网](https://y0sif.github.io/whisrs/) · 个人维护

**Linux 桌面语音工具：热键听写、朗读与语音驱动 LLM 命令**

以 Rust 编写的语音转文字后台守护进程与 CLI：按热键说话，文字以真实按键输入到光标处，支持 Wayland 与 X11（Hyprland、Sway、Niri、GNOME、KDE 等）。转写后端可在云端（Groq、Deepgram、OpenAI、OpenRouter）或本地（whisper.cpp、Parakeet、Cohere Transcribe，支持 Vulkan/CUDA/HIP GPU 构建）运行。附加功能：选中文本朗读、LLM 改写、语音驱动编码代理、会议转写生成带说话人名的 Markdown 记录并通过 MCP 暴露给代理。安装脚本、AUR、cargo、nixpkgs 及预编译包分发。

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

- 云端与完全离线双路径：whisper.cpp/Parakeet/Cohere Transcribe 本地运行，GPU 经 Vulkan/CUDA/HIP 加速
- 语音驱动编码代理：Claude Code、OpenCode、Codex、GitHub Copilot 各配热键并通过 TTS 语音回复
- 会议转写：麦克风+系统音频合并为带时间戳与说话人名的 Markdown，附 MCP 只读服务器供代理检索
- 流式听写支持 IBus/Fcitx 5 实时预览，按键盘布局（含 AltGr/死键）真实打字

## 适用场景

- 在 Wayland/Hyprland 环境下任意应用中热键语音输入文字
- 完全离线环境做语音听写与会议记录
- 用语音向编码代理下达任务并听取语音答复
- 为会议或通话录制生成带说话人名的文字稿

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L14: **Voice for the Linux desktop: dictation, read-aloud, meeting transcription, voice-driven LLM commands and coding a
> L16: Speech-to-text for Wayland, X11, Hyprland, Sway, Niri, GNOME, and KDE. Press a hotkey, speak, and your words appear
> L25: - **Offline, on CPU or GPU**: whisper.cpp, Parakeet and Cohere Transcribe models run on your machine; a Vulkan, CUD

## 星数曲线

```mermaid
xychart-beta
    title "y0sif/whisrs 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 159 --> 187
    line [161, 163, 165, 166, 168, 169, 170, 172, 173, 174, 175, 176, 177, 178, 185]
```

2026-12-02 161 → 2026-12-31 185（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a6b5766f6090` · [字段定义](../../DATASET.md)*
