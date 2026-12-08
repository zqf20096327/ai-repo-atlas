# jamiepine/voicebox

⭐ 61,895 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/jamiepine/voicebox) · [官网](https://voicebox.sh) · 个人维护

**本地运行的 AI 语音工作室：克隆声音、生成语音、全局听写**

Voicebox 是本地优先的开源语音应用，整合 9 个 TTS 引擎（Qwen3-TTS、Chatterbox、Kokoro 等）支持 23 种语言的零样本克隆与语音生成，并内置基于 Whisper 的语音转文字与全局听写快捷键。提供 REST API 与 MCP 服务器，可将语音输出接入支持 MCP 的 agent；支持 OpenAI 兼容的 /v1/audio/speech 端点。桌面端基于 Tauri 构建，提供 macOS/Windows/Linux 安装包及 Docker 方式；GPU 后端依赖 CUDA/ROCm/MLX，OmniVoice 引擎权重为非商业许可。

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

- 9 个可切换的 TTS 引擎，支持零样本声音克隆与 23 种语言
- 基于 Whisper 的语音转文字与全局听写热键（macOS 自动粘贴）
- OpenAI 兼容 API 与内置 MCP 服务器，支持 agent 语音输出
- 自动分块与交叉淡化支持长文本生成，多轨 Stories 编辑器导出 M4B/MP3

## 适用场景

- 用几秒参考音频克隆声音并批量生成配音或有声书
- 全局快捷键语音听写输入到任意应用
- 给 Claude Code 等 MCP agent 配置自定义语音输出
- 在本地离线环境下处理语音合成与转写，数据不出本机

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L73: Voicebox is a **local-first AI voice studio** — a free and open-source alternative to **ElevenLabs** and **WisprFlo
> L78: - **9 TTS engines** — Qwen3-TTS, Qwen CustomVoice, Qwen VoiceDesign, LuxTTS, Chatterbox Multilingual, Chatterbox Tu
> L85: - **Voice input** — global dictation hotkey with push-to-talk and toggle modes, accessibility-verified auto-paste o

## 星数曲线

```mermaid
xychart-beta
    title "jamiepine/voicebox 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 59941 --> 62072
    line [60118, 60381, 60455, 60520, 60576, 60629, 60698, 60765, 60824, 60896, 60953, 60984, 61083, 61145, 61215, 61315, 61349, 61405, 61443, 61511, 61619, 61679, 61739, 61798, 61848, 61895, 61895]
```

2026-11-08 60,118 → 2026-12-08 61,895（+1,777）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `748bd13ddb8a` · [字段定义](../../DATASET.md)*
