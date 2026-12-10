# y0sif/whisrs

⭐ 168 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/y0sif/whisrs) · [官网](https://y0sif.github.io/whisrs/) · 个人维护

**Linux 桌面语音工具：听写、朗读、会议转录与语音驱动 LLM 命令**

以 Rust 编写的后台守护进程加 CLI，用户按热键说话，文本以真实按键输入到光标处；支持朗读所选文本、用 LLM 改写、把语音任务交给编码代理，并可录制麦克风与系统音频生成带说话人名的 Markdown 转录。语音识别可选云端（Groq、Deepgram、OpenAI、OpenRouter）或通过 whisper.cpp 完全离线运行，支持 Vulkan/CUDA/HIP GPU 构建。适配 Wayland 与 X11 下的 Hyprland、Sway、Niri、GNOME、KDE 等，MIT 许可。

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

- 热键听写：文本以键盘布局原生按键（含 AltGr 与死键）输入到任意应用
- 离线识别走 whisper.cpp，支持 Vulkan/CUDA/HIP 的 CPU/GPU 构建
- 语音驱动编码代理（Claude Code、OpenCode、Codex、GitHub Copilot）并通过 TTS 朗读回复
- 会议转录合并麦克风与系统音频，输出带时间戳与说话人名的 Markdown，并附带只读 MCP 服务器

## 适用场景

- 在 Wayland/X11 桌面上按热键随时语音输入文字
- 无网络环境下完全离线做语音听写与转录
- 用语音向编码代理下达任务并听取口头答复
- 录制线上会议并把麦克风与系统音频转成一份带说话人的转录稿

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L14: **Voice for the Linux desktop: dictation, read-aloud, meeting transcription, voice-driven LLM commands and coding a
> L16: Speech-to-text for Wayland, X11, Hyprland, Sway, Niri, GNOME, and KDE. Press a hotkey, speak, and your words appear

## 星数曲线

```mermaid
xychart-beta
    title "y0sif/whisrs 星数(近 16 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10"]
    y-axis "stars" 149 --> 169
    line [150, 151, 152, 153, 154, 155, 156, 157, 158, 159, 160, 161, 163, 165, 166, 168]
```

2026-11-11 150 → 2026-12-10 168（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5f1e7745c7cb` · [字段定义](../../DATASET.md)*
