# jamiepine/voicebox

⭐ 62,431 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/jamiepine/voicebox) · [官网](https://voicebox.sh) · 个人维护

**本地运行的 AI 语音工作室：克隆声音、生成语音、全局听写**

开源本地语音应用，集成 9 个 TTS 引擎（Qwen3-TTS、Chatterbox、Kokoro、OmniVoice 等）支持零样本声音克隆与 23 种语言生成；内置 Whisper 语音识别实现全局热键听写并可自动粘贴到任意应用；通过 voicebox_speak 工具与 MCP 协议为 AI agent 提供语音输出；附带 OpenAI 兼容 REST API、8 种后期音频效果、无限长度自动分块与多轨故事编辑器。提供 macOS/Windows/Linux 安装包与 Docker 部署，模型与数据不离开本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 11.3 天,年发版 25,96 位贡献者
- 涨星:近 1 天 **+208**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP

## 能力要点

- 9 个 TTS 引擎可按代切换，覆盖 23 种语言的零样本声音克隆
- Whisper 驱动的全局听写热键，macOS 上无障碍自动粘贴
- 内置 MCP 服务器与 OpenAI 兼容 API（/v1/audio/speech、/v1/models）
- Tauri/Rust 构建，支持 macOS MLX/Metal、Windows CUDA、Linux CUDA/ROCm

## 适用场景

- 克隆自己的声音给播客或有声书配音
- 全局热键把语音转文字输入到任意应用
- 让 Claude Code/Cursor 等 agent 用我克隆的声音说话
- 完全本地运行处理语音数据，不上传云端

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L73: Voicebox is a **local-first AI voice studio** — a free and open-source alternative to **ElevenLabs** and **WisprFlo
> L85: - **Voice input** — global dictation hotkey with push-to-talk and toggle modes, accessibility-verified auto-paste o
> L214: Voicebox runs OpenAI Whisper for transcription — the same model that backs dictation, the Captures tab, and the `/

## 星数曲线

```mermaid
xychart-beta
    title "jamiepine/voicebox 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 60329 --> 62622
    line [60520, 60576, 60629, 60698, 60765, 60824, 60896, 60953, 60984, 61083, 61145, 61215, 61315, 61349, 61405, 61443, 61511, 61619, 61679, 61739, 61798, 61848, 61895, 61974, 62431, 62431]
```

2026-11-12 60,520 → 2026-12-11 62,431（+1,911）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7f021fa20c28` · [字段定义](../../DATASET.md)*
