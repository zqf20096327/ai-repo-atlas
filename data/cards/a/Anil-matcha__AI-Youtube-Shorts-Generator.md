# Anil-matcha/AI-Youtube-Shorts-Generator

⭐ 6,739 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) · [官网](https://www.vadoo.tv/ai-youtube-shorts-generator) · 个人维护

**把长 YouTube 视频自动切成 9:16 短视频的开源 CLI 工具**

输入一个长视频 URL，经下载、Whisper 转录、LLM 高光排序、去重与自动竖裁，输出带病毒式评分、开场钩子句和理由说明的 mp4 短片。提供两种运行模式：默认 API 模式通过 MuAPI 一站式完成；本地模式用 yt-dlp、faster-whisper（CPU/CUDA）与 ffmpeg/OpenCV 人脸跟踪离线执行，仅 LLM 排序步骤需调用 OpenAI 或 Gemini。长视频自动分块（>30 分钟按 20 分钟重叠切分），支持 CLI 与 Python 库两种用法，MIT 许可可自托管。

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

- LLM 按 8 类病毒信号（钩子、情绪峰值、冲突等）排序高光并输出 0–100 评分与理由
- API/本地双模式：本地模式仅 LLM 步骤联网，转录与裁剪均在本机执行
- 长视频自动重叠分块与按分数去重，避免漏切与重复片段
- 支持 --output-json 输出完整转录与候选片段，便于下游自动化

## 适用场景

- 把播客/访谈长视频批量切成 TikTok/Reels/Shorts 竖版短片
- 不想付订阅费、不要水印地给自己频道产出短片
- 把剪辑流水线作为 Python 库嵌入自己的内容生产系统

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L40: - **🔀 Two Modes — API (fast) or Local (offline)**: Default `--mode api` uses MuAPI for download/transcription/cropp
> L189: 5. **Highlight ranking**: An LLM scans the transcript through a virality framework — hook moments, emotional peaks

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/AI-Youtube-Shorts-Generator 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5745 --> 6817
    line [5834, 5901, 5963, 5993, 6025, 6069, 6103, 6158, 6195, 6251, 6322, 6366, 6425, 6470, 6518, 6567, 6584, 6604, 6613, 6634, 6652, 6680, 6697, 6708, 6717, 6728, 6728]
```

2026-11-08 5,834 → 2026-12-08 6,728（+894）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ca63a34d65fa` · [字段定义](../../DATASET.md)*
