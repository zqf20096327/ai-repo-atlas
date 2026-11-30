# imlewc/video-to-subtitle-summary-skill

⭐ 272 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/imlewc/video-to-subtitle-summary-skill) · [官网](https://top9.cc) · 个人维护 · 中文 README

**让 Codex/Claude Code 一句话完成视频转字幕与 AI 摘要的 Skill**

以 Codex / Claude Code Skill 形式分发：将抖音、小红书、B 站、X/Twitter、YouTube 链接或本地音视频转为文字稿、SRT 字幕、AI 摘要与抖音评论洞察，并支持抖音博主主页批量拆解。云端模式仅需 Python 3 与 i琢片 API Key（按积分计费）；本地模式可选安装 FFmpeg、yt-dlp、faster-whisper 生成字幕。提供 git clone 安装方式与私有化部署联系方式。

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

- 云端一站式分析：视频转录、摘要与抖音评论洞察，免装 FFmpeg/Whisper
- faster-whisper 本地转写生成 .srt 字幕，本地文件无 API 费用
- yt-dlp 抓取 YouTube 人工/自动字幕并总结
- 抖音对标博主主页批量拉取作品与点赞/评论数据

## 适用场景

- 粘贴抖音/小红书/B 站视频链接，让 Agent 提取字幕与重点摘要
- 批量拆解对标博主的爆款视频，整理开头钩子和话术结构
- 将本地 mp4/mp3 转写为可剪辑对齐的 SRT 字幕
- 企业内网私有化部署做视频内容分析

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: 一个 **Codex / Claude Code Skill**，基于 **i琢片（top9.cc）** 将抖音、小红书、B 站、X/Twitter、YouTube 视频与本地音视频自动转换为文字稿、SRT 字幕、AI 摘要与**抖
> L25: |**云端一站式分析（推荐）**|抖音/小红书/B 站/X 视频摘要、完整转录、**抖音评论区痛点洞察**|仅需 Python 3 + `AI_DOUYIN_API_KEY`（**免装 FFmpeg / Whisper**）|**
> L27: |**直链解析 + 本地 SRT**|需要导出可编辑 `.srt` 字幕、剪辑对齐、或本地 `.mp4`/`.mp3` 转写|Python 3 + FFmpeg + `faster-whisper`|在线直链解析 **10 积分/

## 星数曲线

```mermaid
xychart-beta
    title "imlewc/video-to-subtitle-summary-skill 星数(近 22 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 228 --> 276
    line [236, 237, 238, 240, 242, 232, 250, 251, 253, 255, 257, 258, 259, 260, 262, 263, 265, 269, 270, 271, 272, 272]
```

2026-10-28 236 → 2026-11-30 272（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `04f13bde8889` · [字段定义](../../DATASET.md)*
