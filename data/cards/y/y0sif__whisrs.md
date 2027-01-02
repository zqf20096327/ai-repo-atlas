# y0sif/whisrs

⭐ 194 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/y0sif/whisrs) · [官网](https://y0sif.github.io/whisrs/) · 个人维护

**Linux 桌面语音工具：听写、朗读、会议转录与语音驱动 LLM 命令**

以 Rust 编写的语音到文本守护进程与 CLI，按热键在光标处输入口述文本，支持朗读选中文本、用 LLM 改写选区、给编码代理发语音任务，以及把麦克风与系统音频合成带时间戳和说话人名的会议转录。语音识别可用云端（Groq、Deepgram、OpenAI、OpenRouter）或本地 whisper.cpp/Parakeet/Cohere Transcribe 完全离线运行，GPU 走 Vulkan/CUDA/HIP 构建。安装脚本、AUR、Cargo、Nix、预编译包多种途径，MIT 许可。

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

- 云端或完全离线的语音识别后端可选（whisper.cpp/Parakeet/Cohere Transcribe 本地运行）
- 会议转录输出带时间戳与说话人名的 Markdown，并提供只读 MCP 服务器供 agent 检索录音
- 语音驱动 LLM 改写文本与语音驱动编码代理（Claude Code、OpenCode、Codex、GitHub Copilot）
- 支持 Wayland 全部合成器与 X11（Hyprland、Sway、Niri、GNOME、KDE）

## 适用场景

- 在任意 Linux 应用中按热键口述输入文字
- 离线环境下进行语音听写，音频不出本机
- 录制并转录线上会议，生成带说话人名的纪要
- 用语音向编码代理下达任务并听取口播回复

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L14: **Voice for the Linux desktop: dictation, read-aloud, meeting transcription, voice-driven LLM commands and coding a
> L16: Speech-to-text for Wayland, X11, Hyprland, Sway, Niri, GNOME, and KDE. Press a hotkey, speak, and your words appear

## 星数曲线

```mermaid
xychart-beta
    title "y0sif/whisrs 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 163 --> 194
    line [165, 166, 168, 169, 170, 172, 173, 174, 175, 176, 177, 178, 185, 192, 192]
```

2026-12-04 165 → 2027-01-02 192（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `993b306468d4` · [字段定义](../../DATASET.md)*
