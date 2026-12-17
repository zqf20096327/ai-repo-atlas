# yldm-tech/kando

⭐ 131 · Go · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/yldm-tech/kando) · [官网](http://kando.yldm.ai/) · 组织维护 · 中文 README

**从目标语言视频学语言的桌面应用：转录、翻译、双语字幕**

用 Go 编写、无 Web 视图的桌面应用：粘贴 YouTube/Bilibili 链接或拖入本地视频/音频文件，经 yt-dlp 下载，在本机用 whisper.cpp 做语音识别（内置 Silero 语音活动检测、词级时间戳、逐句切分），通过 OpenAI 兼容 API 逐行翻译并校对转写稿，生成原文与双语 SRT 字幕后随片播放。播放器支持逐句复读、循环、逐行暂停（跟读/听写）、字幕切换与断点续播。界面提供英/简中/繁中/日/韩五种语言，默认简体中文。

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

- 本机 whisper.cpp 语音识别，内置 Silero VAD 与词级时间戳（DTW）切分
- 经 yt-dlp 支持多站点下载、播放列表/频道/内置浏览器/浏览器扩展添加视频
- 任一 OpenAI 兼容聊天 API 翻译，含转写稿校对、补译与重译流程
- 双语 SRT 输出，播放器支持逐句循环、逐行暂停与字幕样式调节

## 适用场景

- 看 YouTube/Bilibili 目标语言视频时配双语字幕学语言
- 把本地剧集文件夹批量做字幕，按集数排序管理
- 用跟读与逐句暂停做口语练习和听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L15: Kando is a desktop app for learning a language from videos in that language. Paste a YouTube or Bilibili link, or d
> L29: - Speech is recognized on your computer with whisper.cpp. Kando first finds where people speak, with the Silero voi
> L30: - Lines are translated by EveryAPI by default, or by any OpenAI-compatible chat API: Settings › AI Service has pres

## 星数曲线

```mermaid
xychart-beta
    title "yldm-tech/kando 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 122 --> 132
    line [123, 124, 125, 128, 129, 130, 131, 131]
```

2026-12-03 123 → 2026-12-17 131（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1c2889a57738` · [字段定义](../../DATASET.md)*
