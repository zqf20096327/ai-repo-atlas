# Anil-matcha/AI-Youtube-Shorts-Generator

⭐ 6,776 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) · [官网](https://www.vadoo.tv/ai-youtube-shorts-generator) · 个人维护

**将长视频转为 9:16 短视频切片的开源工具**

读取 YouTube 长视频链接，通过 LLM 对转录文本进行高光片段排序（带 0–100 分、hook 句与理由）、重叠去重、长视频分块（>30 分钟自动切 20 分钟块），再自动裁切为 9:16 等任意比例的 mp4。提供两种模式：默认 API 模式经 MuAPI 完成下载/转录/裁切；local 模式用 yt-dlp、faster-whisper（CPU/CUDA）、ffmpeg/OpenCV 人脸跟踪在本机运行，仅 LLM 步骤远程。MIT 许可，可自托管，提供 CLI 与 Python 库及 JSON 输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 按传播力框架对高光片段排序并输出分数、hook 与理由
- 双模式：MuAPI API 模式或本机 yt-dlp + faster-whisper + ffmpeg/OpenCV 模式
- 长视频自动分块（带重叠）与按分数去重
- CLI 与 Python 库双形态，支持 --output-json 与 xargs 批处理

## 适用场景

- 把播客/访谈长视频批量切成短视频发布到 TikTok/Reels/Shorts
- 自托管流水线中程序化生成切片并读取 JSON 结果
- 本地离线处理受信任的本地视频文件

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **The open-source alternative to Opus Clip, Vidyo.ai, Klap, SubMagic, 2short.ai, and other AI clipping tools.** Drop
> L40: - **🔀 Two Modes — API (fast) or Local (offline)**: Default `--mode api` uses MuAPI for download/transcription/cropp
> L185: 1. **Download**: Fetches the source video from YouTube

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/AI-Youtube-Shorts-Generator 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 5950 --> 6851
    line [6025, 6069, 6103, 6158, 6195, 6251, 6322, 6366, 6425, 6470, 6518, 6567, 6584, 6604, 6613, 6634, 6652, 6680, 6697, 6708, 6717, 6728, 6739, 6758, 6776]
```

2026-11-13 6,025 → 2026-12-12 6,776（+751）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7be0240f42e4` · [字段定义](../../DATASET.md)*
