# y0sif/whisrs

⭐ 185 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/y0sif/whisrs) · [官网](https://y0sif.github.io/whisrs/) · 个人维护

**Linux 桌面语音工具：语音输入、朗读与语音驱动的 LLM 命令**

用 Rust 编写的语音转文字后台守护进程与 CLI：按热键说话后文字以真实按键输入到光标处，支持 Wayland 与 X11（Hyprland、Sway、Niri、GNOME、KDE）。语音识别可选云端后端（Groq 默认、Deepgram、OpenAI、OpenRouter）或本地离线（whisper.cpp、Parakeet、Cohere Transcribe）。另提供选中文本朗读（TTS）、语音指令改写文本、语音驱动编码 agent、会议录音转带说话人名的时间戳 Markdown 记录（含只读 MCP server）。MIT 许可，提供安装脚本、AUR、cargo、nixpkgs 与预编译 tarball。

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

- 云端与完全离线两种语音识别路径，本地支持 Vulkan/CUDA/HIP GPU 加速
- 语音驱动编码 agent（Claude Code、OpenCode、Codex、GitHub Copilot）并以 TTS 回答
- 会议录音转带说话人名的时间戳 Markdown 记录，附带只读 MCP server 供 agent 检索
- 按键盘布局输入真实按键（含 AltGr 与死键），流式与批式后端均支持

## 适用场景

- 在 Wayland/X11 桌面任意应用中按热键语音输入文字
- 无网络环境下用本地模型离线听写与朗读
- 用语音向编码 agent 下达任务并听取回复
- 录制线上会议并生成带说话人名的文字记录

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L14: **Voice for the Linux desktop: dictation, read-aloud, meeting transcription, voice-driven LLM commands and coding a
> L16: Speech-to-text for Wayland, X11, Hyprland, Sway, Niri, GNOME, and KDE. Press a hotkey, speak, and your words appear
> L18: Other hotkeys read selected text aloud, rewrite it with an LLM, or hand a task to a coding agent (Claude Code, Open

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ef4b7a0f9025` · [字段定义](../../DATASET.md)*
