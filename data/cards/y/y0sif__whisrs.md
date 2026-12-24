# y0sif/whisrs

⭐ 175 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/y0sif/whisrs) · [官网](https://y0sif.github.io/whisrs/) · 个人维护

**Linux 桌面语音工具：听写、朗读、会议转写与语音驱动 LLM 命令**

以 Rust 编写的语音转文字守护进程与 CLI：按热键说话，文字以真实按键输入到光标处，支持 Wayland 与 X11（Hyprland、Sway、Niri、GNOME、KDE 等）。转写可在云端（Groq、Deepgram、OpenAI、OpenRouter）运行，也可通过 whisper.cpp、Parakeet 或 Cohere Transcribe 完全离线。其他热键可朗读选中文本、用 LLM 改写，或将任务交给编码 agent；支持录制麦克风与系统音频生成带时间戳和说话人名的会议转写。MIT 许可开源，提供安装脚本、AUR、Cargo、Nix 与预编译包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按热键即说即输入，支持键盘布局原生按键（含 AltGr 和死键）
- 云端或完全离线转写（whisper.cpp/Parakeet/Cohere Transcribe，Vulkan/CUDA/HIP GPU 加速）
- 语音驱动 LLM 命令与编码 agent（Claude Code、OpenCode、Codex、GitHub Copilot）
- 会议转写输出带时间戳与说话人名的 Markdown，并提供只读 MCP 服务器供 agent 检索

## 适用场景

- 在 Linux 桌面任意应用中按热键语音输入文字
- 录制并转写线上会议，生成带说话人的记录与摘要
- 用语音口述指令让编码 agent 执行任务并口头回复
- 无网络或不愿音频出机的离线听写场景

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L14: **Voice for the Linux desktop: dictation, read-aloud, meeting transcription, voice-driven LLM commands and coding a
> L16: Speech-to-text for Wayland, X11, Hyprland, Sway, Niri, GNOME, and KDE. Press a hotkey, speak, and your words appear

## 星数曲线

```mermaid
xychart-beta
    title "y0sif/whisrs 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 157 --> 176
    line [158, 159, 160, 161, 163, 165, 166, 168, 169, 170, 172, 173, 174, 175, 175]
```

2026-11-25 158 → 2026-12-24 175（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e20c15b21151` · [字段定义](../../DATASET.md)*
