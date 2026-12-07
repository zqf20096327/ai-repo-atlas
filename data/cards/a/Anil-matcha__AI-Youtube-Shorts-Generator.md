# Anil-matcha/AI-Youtube-Shorts-Generator

⭐ 6,728 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) · [官网](https://www.vadoo.tv/ai-youtube-shorts-generator) · 个人维护

**把长视频 YouTube 链接自动生成 9:16 竖屏短片的 CLI 工具**

以 CLI 与 Python 库形式提供的开源视频短片生成工具：输入 YouTube URL 或本地视频文件，经下载、Whisper 转录、LLM 按「传播力框架」（钩子、情绪峰值、冲突等信号）对片段打分排序、去重、自动竖屏裁剪，输出带标题、分数与理由的 mp4 短片。提供 API 与 local 两种模式：默认 API 模式依赖 MuAPI 完成全流程；local 模式用 yt-dlp/faster-whisper/ffmpeg/OpenCV 本地运行，仅 LLM 调用走远程。超过 30 分钟的视频自动分块处理。MIT 许可，可自托管。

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

- LLM 高光检测输出每个片段的传播力评分、开场钩子与理由
- 双模式：MuAPI API 模式或本地 faster-whisper + ffmpeg/OpenCV 模式
- 超 30 分钟视频自动重叠分块，候选片段按分数去重
- 支持 --output-json 输出完整结果供下游自动化

## 适用场景

- 把播客/访谈长视频批量切成竖屏短视频
- 为 TikTok/Reels/Shorts 生成 9:16 素材
- 在自己的内容管线中通过 Python 库与 JSON 输出集成剪辑流程

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L40: - **🔀 Two Modes — API (fast) or Local (offline)**: Default `--mode api` uses MuAPI for download/transcription/cropp
> L185: 1. **Download**: Fetches the source video from YouTube
> L189: 5. **Highlight ranking**: An LLM scans the transcript through a virality framework — hook moments, emotional peaks

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/AI-Youtube-Shorts-Generator 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 5469 --> 6842
    line [5583, 5834, 5901, 5963, 5993, 6025, 6069, 6103, 6158, 6195, 6251, 6322, 6366, 6425, 6470, 6518, 6567, 6584, 6604, 6613, 6634, 6652, 6680, 6697, 6708, 6717, 6728]
```

2026-11-07 5,583 → 2026-12-07 6,728（+1,145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `9eaf17aa8c49` · [字段定义](../../DATASET.md)*
