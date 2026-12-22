# happytunesai/MidiEditor_AI

⭐ 32 · C++ · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/happytunesai/MidiEditor_AI) · [官网](https://midieditor-ai.de/) · 个人维护

**内置 MidiPilot AI 助手的 MIDI 编辑器：自然语言作曲与编辑**

基于 Meowchestra/MidiEditor 分支的桌面 MIDI 编辑器，集成 MidiPilot 聊天面板，可用自然语言作曲、编曲、分析、编辑 MIDI 事件，提供 Agent 多步工具调用、Creator（语言模型规划+MIDI 模型逐段作曲）、Simple（SSE 流式）三种模式。内置模型管理器在本地下载并运行 MIDI 生成与转录模型，无需 Python/服务器/账号；转录功能可将录音转成 MIDI。编辑器本身支持 Guitar Pro/MusicXML/MuseScore/SID 导入、MusicXML 与音频导出、内置 FluidSynth 播放，并提供多组 FFXIV 吟游诗人演奏相关工具。仅提供 Windows 平台发布版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MidiPilot AI Copilot 支持自然语言作曲、编辑、变换 MIDI，含 Agent 多步工具调用与逐步撤销
- 本地模型管理器下载 MIDI 生成/转录模型，可跑在 CPU 或 NVIDIA 显卡上
- 支持 Guitar Pro（GP1-GP8）、MusicXML、MuseScore、.sid 导入与 MusicXML/WAV/FLAC/OGG/MP3 导出
- 内置 FluidSynth 与 SF2/SF3 SoundFont 播放，含 FFXIV Bard 模式与可玩性检查工具集

## 适用场景

- 用自然语言让 AI 续写或新写一段 MIDI 乐曲，从多个变体中挑选
- 把录音转录成多轨 MIDI，再在编辑器里修改
- 为 FFXIV 吟游诗人演奏准备并检查 MIDI 文件的合规性
- 导入 Guitar Pro 或 MuseScore 文件转为 MIDI 编辑

## 场景标签

 · 领域:音乐/音频工具

## 证据(README 行号)

> L24: MidiEditor AI is a free MIDI editor with **MidiPilot** - an integrated AI copilot that can compose, arrange, analyz
> L55: |📦 **Models on Your PC**|A model manager downloads the models that run inside the editor - no Python, no server, no

## 星数曲线

```mermaid
xychart-beta
    title "happytunesai/MidiEditor_AI 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-18", "2026-12-22"]
    y-axis "stars" 25 --> 33
    line [26, 27, 28, 30, 31, 32, 32]
```

2026-11-23 26 → 2026-12-22 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1cb7525c044f` · [字段定义](../../DATASET.md)*
