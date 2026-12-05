# yldm-tech/kando

⭐ 125 · Go · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/yldm-tech/kando) · [官网](http://kando.yldm.ai/) · 组织维护 · 中文 README

**看目标语言视频学语言的桌面应用：下载、本地转录、双语字幕播放**

Kando 是一个以视频为素材的语言学习桌面应用：粘贴 YouTube/Bilibili 链接或拖入本地视频/音频文件，用 yt-dlp 下载，在本机以 whisper.cpp 转录语音（内置 Silero VAD 过滤无语音片段），再经 OpenAI 兼容接口逐行翻译，播放器以双语字幕呈现。支持播放列表/频道批量添加、内置浏览器与浏览器扩展、七档 whisper 模型选择（含 hf-mirror.com 下载源）、翻译校对、字幕导出 SRT，以及逐句循环、暂停等学习功能。界面提供五种语言。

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

- whisper.cpp 本机转录，配 Silero VAD 与 DTW 词级时间戳
- 翻译走 OpenAI 兼容接口，预置多家服务商及 Ollama/LM Studio 本地端点
- AI 译前校对：依据标题与上下文修正听写错误但不改写句子
- 逐句循环、逐行暂停（shadowing）、剪辑分段等学习播放功能

## 适用场景

- 用 YouTube/Bilibili 上的目标语言视频做听力与跟读练习
- 为本地视频批量生成原语+译文双语 SRT 字幕
- 对已有转录做译前校对并翻译成其他语言

## 场景标签

 · 领域:教育/语言学习工具

## 证据(README 行号)

> L15: Kando is a desktop app for learning a language from videos in that language. Paste a YouTube or Bilibili link, or d
> L29: - Speech is recognized on your computer with whisper.cpp. Kando first finds where people speak, with the Silero voi
> L30: - Lines are translated by EveryAPI by default, or by any OpenAI-compatible chat API: Settings › AI Service has pres

## 星数曲线

```mermaid
xychart-beta
    title "yldm-tech/kando 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 122 --> 126
    line [123, 124, 125]
```

2026-12-03 123 → 2026-12-05 125（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `cbf60c4ccd79` · [字段定义](../../DATASET.md)*
