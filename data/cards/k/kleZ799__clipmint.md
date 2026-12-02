# kleZ799/clipmint

⭐ 76 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/kleZ799/clipmint) · [官网](https://klez799.github.io/clipmint/) · 个人维护

**本地运行的 AI 长视频切条工具，生成带字幕的短视频**

开源桌面应用，把播客、访谈、vlog、教程和游戏直播 VOD 切成 9:16 的 Shorts/Reels/TikTok：本地 faster-whisper 转录，按视频类型（直播/vlog/播客/教程/体育）用不同规则挑选片段，逐词烧录字幕、剪掉冷场、生成标题与标签，可直接或定时上传 YouTube。视频不出本机，仅转录文本发给排名用 AI；提供 Gemini→Groq→OpenRouter→Ollama→OpenAI→Claude 的降级链。自带打包版，无需安装 Python 或 ffmpeg。Mac/Linux 构建为未实测的 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 faster-whisper 转录，视频不上传，仅转录文本发给排名 AI
- 按视频类型（直播/vlog/播客/教程/体育）分别排名并解释每条片段的得分理由
- 多 AI 供应商降级链：Gemini→Groq→OpenRouter→Ollama→OpenAI→Claude
- 摄像头叠加游戏画面、人脸跟随裁剪、定时批量上传 YouTube

## 适用场景

- 把游戏直播 VOD 当天切成带字幕的 Shorts
- 把播客/访谈自动切成多平台短视频并定时发布
- 全本地化处理（Ollama），转录与画面不出本机

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: A free, open-source AI clip generator for podcasts, interviews, vlogs,
> L163: Transcribes the audio locally with faster-whisper, then ranks every moment for
> L122: **Gemini → Groq → OpenRouter → Ollama → OpenAI → Claude**, free before paid, switching on a spent quota *or* on

## 星数曲线

```mermaid
xychart-beta
    title "kleZ799/clipmint 星数(近 24 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 14 --> 81
    line [24, 25, 27, 28, 19, 34, 36, 38, 39, 40, 41, 42, 46, 50, 53, 57, 60, 65, 66, 71, 73, 74, 75, 76]
```

2026-10-30 24 → 2026-12-02 76（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `32fa145a2b08` · [字段定义](../../DATASET.md)*
