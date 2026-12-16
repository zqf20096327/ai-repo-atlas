# Anil-matcha/AI-Youtube-Shorts-Generator

⭐ 6,811 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) · [官网](https://www.vadoo.tv/ai-youtube-shorts-generator) · 个人维护

**把长 YouTube 视频转为 9:16 短视频切片的开源工具**

输入长视频 URL 或本地文件，经下载、Whisper 转录、LLM 依传播性框架排序高光片段、去重合并后自动裁切为竖版 mp4。提供 API 模式（经 MuAPI 云端完成全流程）与本地模式（yt-dlp、faster-whisper、ffmpeg/OpenCV 在本机执行，仅 LLM 调用远端，可选 OpenAI 或 Gemini）。以 CLI 和 Python 库形式提供，支持 JSON 输出与批量处理；30 分钟以上视频自动分块。API 模式需 MuAPI key，本地模式需 ffmpeg 与 LLM key。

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

- 两种运行模式：MuAPI API 模式（默认）与本地离线模式
- LLM 按传播性框架给片段打分并输出 hook 句与理由
- 本地模式支持 faster-whisper（CPU/CUDA）与 OpenCV 人脸跟踪裁切
- CLI + Python 库 + JSON 输出，支持 xargs 批量处理

## 适用场景

- 把播客/访谈等长视频切成多个竖版短视频发布到 TikTok/Reels
- 自托管处理大量视频且不按条计费
- 在自有流水线中导入 generate_shorts 函数做切片自动化

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **The open-source alternative to Opus Clip, Vidyo.ai, Klap, SubMagic, 2short.ai, and other AI clipping tools.** Drop
> L40: - **🔀 Two Modes — API (fast) or Local (offline)**: Default `--mode api` uses MuAPI for download/transcription/cropp
> L43: - **🎤 Whisper Transcription, Your Choice**: Cloud (`/openai-whisper` via MuAPI) or local (`faster-whisper`, CPU or 

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/AI-Youtube-Shorts-Generator 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 6094 --> 6870
    line [6158, 6195, 6251, 6322, 6366, 6425, 6470, 6518, 6567, 6584, 6604, 6613, 6634, 6652, 6680, 6697, 6708, 6717, 6728, 6739, 6758, 6776, 6779, 6785, 6795, 6806]
```

2026-11-17 6,158 → 2026-12-16 6,806（+648）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `5ee155104cd7` · [字段定义](../../DATASET.md)*
