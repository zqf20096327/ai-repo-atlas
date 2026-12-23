# kleZ799/clipmint

⭐ 93 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/kleZ799/clipmint) · [官网](https://clipmint.dev) · 个人维护

**本地运行的 AI 视频切片工具：长视频自动转带字幕短视频**

开源桌面应用，将播客、访谈、vlog、教程、游戏直播 VOD 等长视频自动切成 9:16 短视频：识别视频类型并按对应规则挑选片段、逐词烧录字幕、剪除停顿、生成标题与标签，评分说明排序理由。转录用本地 faster-whisper，仅转录文本发送给排名用 LLM；LLM 提供多提供商回退链（Gemini→Groq→OpenRouter→Ollama→Custom→OpenAI→Claude），也可全本地运行。支持上传 YouTube 及定时发布。提供 Windows/macOS/Linux 下载包，无需安装 Python 或 ffmpeg。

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

- 本地 Whisper 转录，仅转录文本发往排名 LLM
- 多提供商回退链：Gemini→Groq→OpenRouter→Ollama→Custom→OpenAI→Claude
- 摄像头画面叠于游戏画面上方的人脸跟踪裁切
- 逐词字幕四种样式，支持 Hinglish 印地语字幕

## 适用场景

- 把游戏直播 VOD 自动切成竖屏 Shorts 并排期发布到 YouTube
- 播客/访谈自动找高光时刻生成标题与标签
- 全程离线用 Ollama 本地模型排名，视频不上传

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: A free, open-source AI clip generator for podcasts, interviews, vlogs,
> L20: uploaded unless you press Upload — transcription runs on your PC, and only the
> L156: **Gemini → Groq → OpenRouter → Ollama → Custom → OpenAI → Claude**, free before paid, switching on a spent quota *

## 星数曲线

```mermaid
xychart-beta
    title "kleZ799/clipmint 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 64 --> 95
    line [66, 71, 73, 74, 75, 76, 79, 80, 82, 83, 82, 84, 86, 88, 89, 91, 93]
```

2026-11-24 66 → 2026-12-23 93（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1f3abd1accb4` · [字段定义](../../DATASET.md)*
