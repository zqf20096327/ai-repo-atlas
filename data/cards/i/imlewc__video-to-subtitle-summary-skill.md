# imlewc/video-to-subtitle-summary-skill

⭐ 289 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/imlewc/video-to-subtitle-summary-skill) · [官网](https://top9.cc) · 个人维护 · 中文 README

**给开发者/创作者的技能：视频转字幕并生成AI摘要**

以 Codex / Claude Code Skill 形式提供的 Python 脚本集，调用 i琢片（top9.cc）云端 API 将抖音、小红书、B 站、X、YouTube 及本地音视频转换为文字稿、SRT 字幕、AI 摘要与抖音评论区洞察，并支持抖音博主主页批量拆解与定时监控推送飞书。云端模式仅需 Python 3 与 API Key；本地生成 SRT 或转写本地文件需额外安装 FFmpeg 与 faster-whisper，YouTube 字幕抓取依赖 yt-dlp。云端按积分计费（1 元 = 100 积分）。另提供网页版、微信小程序、远程 MCP Server、Go CLI 与 OpenAPI 导入等接入方式。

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

- 云端一站式视频转录与AI摘要，免装 FFmpeg / Whisper，仅需 API Key
- 抖音评论区痛点洞察与对标博主主页批量拆解、定时巡检
- 本地 SRT 导出可选 faster-whisper 转写，YouTube 字幕经 yt-dlp 直抓
- 多接入方式：MCP Server、Go CLI、OpenAPI 供 Coze/Dify 等导入

## 适用场景

- 把短视频链接交给 Agent，自动产出字幕、逐字稿与摘要
- 批量拆解对标抖音博主的爆款视频与话术结构
- 为本地视频文件生成可编辑的 SRT 字幕
- 监控竞品抖音号上新并推送到飞书群

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: 一个 **Codex / Claude Code Skill**，基于 **i琢片（top9.cc）** 将抖音、小红书、B 站、X/Twitter、YouTube 视频与本地音视频自动转换为文字稿、SRT 字幕、AI 摘要与**抖
> L49: |**云端一站式分析（推荐）**|抖音/小红书/B 站/X 视频摘要、完整转录、**抖音评论区痛点洞察**|仅需 Python 3 + `AI_DOUYIN_API_KEY`（**免装 FFmpeg / Whisper**）|**
> L53: |**直链解析 + 本地 SRT**|需要导出可编辑 `.srt` 字幕、剪辑对齐、或本地 `.mp4`/`.mp3` 转写|Python 3 + FFmpeg + `faster-whisper`|在线直链解析 **10 积分/

## 星数曲线

```mermaid
xychart-beta
    title "imlewc/video-to-subtitle-summary-skill 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 272 --> 290
    line [273, 277, 280, 281, 284, 283, 285, 286, 287, 288, 289, 289]
```

2026-12-03 273 → 2027-01-01 289（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e5973c62f313` · [字段定义](../../DATASET.md)*
