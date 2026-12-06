# kleZ799/clipmint

⭐ 80 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/kleZ799/clipmint) · [官网](https://clipmint.dev) · 个人维护

**在本地把长视频生成带字幕 Shorts/Reels/TikTok 剪辑的桌面工具**

开源桌面应用，将播客、访谈、vlog、教程、游戏直播 VOD 自动切成 9:16 短视频：本地 faster-whisper 转写、按视频类型选取高光片段、生成逐词字幕、裁剪摄像头画中画、撰写标题与标签，并可上传或定时发布到 YouTube。排名阶段调用云端 LLM（含多提供商回退链）或本地 Ollama 模型，仅转写文本上传。提供 Windows（经测试）、macOS 与 Linux（均为 beta）安装包，无需安装 Python 或 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 faster-whisper 转写，仅转写文本发送给排名用 AI
- 多提供商回退链：Gemini → Groq → OpenRouter → Ollama → OpenAI → Claude
- 自动识别视频类型（直播/vlog/播客/教程/体育）并按对应规则选片段
- 支持摄像头叠放、面部跟随裁剪与四种逐词字幕样式

## 适用场景

- 把游戏直播 VOD 当天剪成带本人反应的 Shorts
- 为播客自动生成高光片段并排期发布到 YouTube 频道
- 在本地离线处理视频、不把素材上传云端

## 场景标签

`视频生成` `语音识别` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: A free, open-source AI clip generator for podcasts, interviews, vlogs,
> L16: uploaded unless you press Upload — transcription runs on your PC, and only the
> L151: **Gemini → Groq → OpenRouter → Ollama → OpenAI → Claude**, free before paid, switching on a spent quota *or* on

## 星数曲线

```mermaid
xychart-beta
    title "kleZ799/clipmint 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 13 --> 86
    line [19, 34, 36, 38, 39, 40, 41, 42, 46, 50, 53, 57, 60, 65, 66, 71, 73, 74, 75, 76, 79, 80, 80]
```

2026-11-06 19 → 2026-12-06 80（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `398cd789b77b` · [字段定义](../../DATASET.md)*
