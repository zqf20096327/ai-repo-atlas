# jamiepine/voicebox

⭐ 63,717 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/jamiepine/voicebox) · [官网](https://voicebox.sh) · 个人维护

**本地运行的 AI 语音工作室：克隆、合成、听写**

本地优先的 AI 语音应用，整合 TTS 与 STT 两个方向：提供 9 个可切换的 TTS 引擎（含 Qwen3-TTS、Chatterbox、Kokoro 等），支持从数秒音频零样本克隆声音、23 种语言合成、音频后处理效果、多轨 Stories 编辑器与导出；语音输入侧提供全局快捷键听写、Whisper 转写与 LLM 润色。通过 REST API 与内置 MCP 服务器把语音 I/O 接入应用与 agent。模型与数据全部留在本机运行。提供 macOS/Windows/Linux 安装包与 Docker。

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

- 9 个 TTS 引擎、23 种语言，支持零样本语音克隆与 50+ 预设音色
- 基于 Whisper 的本地 STT 与全局听写快捷键
- 提供 OpenAI 兼容 API（/v1/audio/speech）与内置 MCP 服务器
- 自动分块与交叉淡入支持长文本，导出 M4B/MP3

## 适用场景

- 用自己的声音给文案、文章生成配音与有声书
- 在任何应用中用全局快捷键语音听写输入文字
- 给支持 MCP 的 agent 配置自定义语音输出
- 制作多角色对话、播客等多轨音频

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L73: Voicebox is a **local-first AI voice studio** — a free and open-source alternative to **ElevenLabs** and **WisprFlo
> L85: - **Voice input** — global dictation hotkey with push-to-talk and toggle modes, accessibility-verified auto-paste o
> L88: - **API-first** — REST API plus a built-in MCP server for integrating voice I/O into your own apps and agents

## 星数曲线

```mermaid
xychart-beta
    title "jamiepine/voicebox 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 61113 --> 63953
    line [61349, 61405, 61443, 61511, 61619, 61679, 61739, 61798, 61848, 61895, 61974, 62431, 62568, 62658, 62725, 62778, 62894, 62975, 63078, 63136, 63201, 63314, 63391, 63452, 63519, 63640, 63717]
```

2026-11-27 61,349 → 2026-12-26 63,717（+2,368）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `827a907f3163` · [字段定义](../../DATASET.md)*
