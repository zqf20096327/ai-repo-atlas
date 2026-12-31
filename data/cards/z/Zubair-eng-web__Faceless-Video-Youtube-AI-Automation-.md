# Zubair-eng-web/Faceless-Video-Youtube-AI-Automation-

⭐ 8 · Python · 推送 2026-12-18 · [GitHub](https://github.com/Zubair-eng-web/Faceless-Video-Youtube-AI-Automation-) · 个人维护 · 中文 README

**面向 YouTube 创作者的主题生成无脸视频自动化平台**

Python + FastAPI + Streamlit 构建的视频生产流水线：输入主题或利基后自动完成研究、脚本、配音（Edge TTS）、素材获取（Pixabay）、FFmpeg 剪辑、词级字幕、缩略图、SEO、事实核查与质量检查，唯一人工步骤是仪表盘审阅批准。支持 Shorts（9:16）与 10-20 分钟长视频两种工作流，覆盖 6 种语言、多频道管理、定时发布至 YouTube。通过 Supabase Google 登录做仪表盘认证。剩余工作在公开发布与积压部分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主题到发布的端到端流水线，唯一人工步骤为审阅批准
- Shorts 与 10-20 分钟长视频两种工作流均已实现
- 6 语言词级动画字幕（libass 的 Hindi/Urdu/Arabic 整形）
- 多频道管理与定时发布，YouTube Data API v3 OAuth

## 适用场景

- 按利基自动批量生产 Shorts 并经审阅后发布到 YouTube
- 制作教育、纪录片类 10-20 分钟长视频
- 同一主题生成多语言视频变体
- 多频道分别管理利基、语言、语音与发布计划

## 场景标签

`工作流自动化` `语音合成` `图像视频处理` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Faceless Video AI
> L3: One topic to a publish-ready YouTube video: research, script, voiceover, visuals, editing, captions, thumbnail, SEO,
> L61: |AI|Google Gemini (`google-genai`)|Model `.env` se; Google Search grounding fact-check ke liye|
> L128: 1. Requirements: Python 3.11+, FFmpeg (`ffmpeg` and `ffprobe` on PATH; for multilingual captions use a build with 

## 星数曲线

```mermaid
xychart-beta
    title "Zubair-eng-web/Faceless-Video-Youtube-AI-Automation- 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-20 7 → 2026-12-31 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6102f82ba591` · [字段定义](../../DATASET.md)*
