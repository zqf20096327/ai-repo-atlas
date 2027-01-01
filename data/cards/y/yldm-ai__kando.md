# yldm-ai/kando

⭐ 137 · Go · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/yldm-ai/kando) · [官网](http://kando.yldm.ai/) · 个人维护 · 中文 README

**看视频学语言的桌面应用：本地转写并生成双语字幕**

用 Go 编写的原生桌面应用：粘贴 YouTube/Bilibili 链接或拖入本地视频/音频文件后，经 yt-dlp 下载，用 whisper.cpp 在本机做语音识别（内置 Silero VAD 预先定位人声、DTW 词级时间戳），再经 OpenAI 兼容 API 逐行翻译，并可用 AI 依据标题与上下文校对转写中的误听词。播放器支持双语/原文/译文/关闭四种字幕模式、逐行循环与跟读停顿，输出原版与双语两份 SRT。界面提供英/简中/繁中/日/韩五种语言，默认简体中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- whisper.cpp 本机语音识别，配 Silero VAD 与 DTW 词级时间戳
- 翻译通过 OpenAI 兼容 API，预置 OpenAI、DeepSeek、Ollama 等 12 个端点
- AI 依据标题与上下文校对转写误听词，仅替换单词不改写句
- 输出双语 SRT，支持浏览器扩展与内置浏览器一键添加视频

## 适用场景

- 把 YouTube/Bilibili 视频转成带双语字幕的学习材料
- 给本地视频和音频文件批量生成翻译字幕
- 用逐行循环、跟读停顿等功能做精听练习

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L15: Kando is a desktop app for learning a language from videos in that language. Paste a YouTube or Bilibili link, or d
> L29: - Speech is recognized on your computer with whisper.cpp. Kando first finds where people speak, with the Silero voi
> L30: - Lines are translated by EveryAPI by default, or by any OpenAI-compatible chat API: Settings › AI Service has pres

## 星数曲线

```mermaid
xychart-beta
    title "yldm-ai/kando 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 130 --> 138
    line [131, 132, 133, 135, 136, 137, 137]
```

2026-12-18 131 → 2027-01-01 137（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `96f45c591a96` · [字段定义](../../DATASET.md)*
