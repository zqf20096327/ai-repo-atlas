# mainza-ai/milimomusic

⭐ 28 · Python · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/mainza-ai/milimomusic) · 个人维护

**开源 AI 音乐生成与多轨 DAW 平台：文字生歌、转谱、分轨制作**

Milimo Music 是一个开源 AI 音乐生成平台与数字音频工作站（DAW），基于 MiniMax Music 3 引擎将自然语言提示与结构化歌词转化为母带级立体声曲目，并提供复调 MIDI 转录、Grand Staff 乐谱、神经分轨（BS-Roformer）、卡拉OK对齐与歌声转换工具。技术栈为 FastAPI + React 19，核心神经推理原生运行于 Apple Silicon MLX；Windows/Linux 下 DAW 功能完整但生成退化为标注的占位合成。安装方式包括 Docker、pip 与源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MiniMax Music 3 引擎在 Apple Silicon 上以 MLX 权重本地推理
- BS-Roformer 6 分轨神经分离与 MuScriptor 复调多乐器转录
- 6 模式 Web Audio DAW：编曲时间线、Piano Roll、MusicXML 乐谱、混音台
- 五 Agent 创作团队（World-Builder/Songwriter/Stylist 等）与多 LLM 提供方接入

## 适用场景

- 用文字提示生成完整编曲并导出 MIDI/MusicXML/音频
- 把现有音频分离成 6 条乐器轨并转成乐谱
- 制作翻唱与 remix（MuLaCover 引擎）
- 歌曲卡拉OK字幕与歌词逐词对齐导出

## 场景标签

 · 领域:音乐/AI 音频创作工具

## 证据(README 行号)

> L29: **Milimo Music** is an open-source AI music generation platform and digital audio workstation (DAW). It bridges the
> L110: - **MiniMax Music 3 Default Engine**: Conditioned on structured multi-section captions (`[Intro]`, `[Verse]`, `[Ch
> L130: - **Multi-Provider LLM Integration**: Native support for **OpenCode Zen (DeepSeek v4 Flash)** as the default runti

## 星数曲线

```mermaid
xychart-beta
    title "mainza-ai/milimomusic 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-10", "2026-12-23", "2026-12-24"]
    y-axis "stars" 22 --> 29
    line [23, 25, 26, 27, 28, 28]
```

2026-11-25 23 → 2026-12-24 28（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1043e59fa706` · [字段定义](../../DATASET.md)*
