# yldm-ai/kando

⭐ 133 · Go · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/yldm-ai/kando) · [官网](http://kando.yldm.ai/) · 组织维护 · 中文 README

**桌面应用：从目标语言视频生成双语字幕辅助学语言**

Kando 是用 Go 编写的桌面语言学习应用：粘贴 YouTube/Bilibili 链接或拖入本地视频，用 yt-dlp 下载，在本机经 whisper.cpp 转写语音（内置 Silero VAD 过滤音乐与静音），通过 OpenAI 兼容模型逐行翻译，并播放带原文与译文的双语字幕。提供内置浏览器、播放列表/频道批量添加、转录校对、SRT 导出、逐句循环与跟读等播放学习功能。界面支持简繁中、英、日、韩五种语言，默认简体中文。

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

- 本机 whisper.cpp 转写，内置 Silero VAD 与 DTW 词级时间戳
- OpenAI 兼容翻译服务，含 OpenAI/DeepSeek/Ollama 等 12 个预设
- 内置浏览器与浏览器扩展，支持登录后下载会员视频
- AI 校对转录中的同音误识词，且不改写原句

## 适用场景

- 看 YouTube/Bilibili 目标语言视频时同步显示双语字幕
- 把本地剧集或播客批量做成带翻译字幕的学习材料
- 用逐句循环和逐句暂停功能做跟读与听写练习
- 导出双语 SRT 给 Plex/Jellyfin 等播放器使用

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L15: Kando is a desktop app for learning a language from videos in that language. Paste a YouTube or Bilibili link, or d
> L29: - Speech is recognized on your computer with whisper.cpp. Kando first finds where people speak, with the Silero voi
> L30: - Lines are translated by EveryAPI by default, or by any OpenAI-compatible chat API: Settings › AI Service has pres

## 星数曲线

```mermaid
xychart-beta
    title "yldm-ai/kando 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 130 --> 134
    line [131, 132, 133, 133]
```

2026-12-18 131 → 2026-12-25 133（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6690963fedf7` · [字段定义](../../DATASET.md)*
