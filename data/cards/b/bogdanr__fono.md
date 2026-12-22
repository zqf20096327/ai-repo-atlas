# bogdanr/fono

⭐ 39 · Rust · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/bogdanr/fono) · [官网](https://fono.page) · 个人维护

**Linux 本地优先的按键说话听写与语音助手程序**

用 Rust 编写的 Linux 优先语音工具：按 F7 将语音转写并输入当前焦点窗口，按 F8 得到逐句朗读的回答；内置 Whisper 语音识别、llama.cpp 本地语言模型、多语言语音合成、唤醒词与设备端声纹识别，默认全部本地运行，各部分可分别切换到约十余家云服务商。还可通过 MCP 给 Claude Code、Codex 等编程代理提供语音，或作为 Home Assistant 的 Wyoming 语音服务。GPL-3.0 许可，提供 Linux 一键安装脚本、发行版包及实验性 macOS/Windows 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- F7 听写/F8 语音问答两个按键操作，支持 X11 与 Wayland
- 内置 Whisper、llama.cpp、Supertonic/Kokoro/Piper 语音合成与唤醒词，24 MB 下载体积
- 各组件可独立切换到 Groq、OpenAI、Anthropic、Deepgram 等云服务商
- 可作服务器运行：Wyoming 接入 Home Assistant，并提供 OpenAI/Ollama 兼容 API

## 适用场景

- 在任意应用中按键口述文字代替打字
- 不联网使用本地模型完成听写和语音问答
- 让编程代理通过语音汇报进度并接收口头指令
- 在 Home Assistant 中用自家硬件提供语音能力

## 场景标签

`语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L23: Speech-to-text, a language model, natural voices, a wake word and voice ID, in one small program. No account, no se
> L60: **An assistant that answers and acts.** The local assistant starts its answer in about ⅓ s on a laptop processor, 2
> L102: |Speech-to-text|Whisper (bundled)|Groq · OpenAI · Gemini · Deepgram · Cartesia · Speechmatics · ElevenLabs · OpenR

## 星数曲线

```mermaid
xychart-beta
    title "bogdanr/fono 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 32 --> 40
    line [33, 34, 35, 36, 37, 38, 39, 39]
```

2026-11-23 33 → 2026-12-22 39（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `88b6232fd00c` · [字段定义](../../DATASET.md)*
