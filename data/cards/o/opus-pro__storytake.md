# opus-pro/storytake

⭐ 15 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/opus-pro/storytake) · [官网](https://open.opus.pro/reelmakeeasy/) · 组织维护

**自托管的 AI 短视频生成器：由你的 Codex/Claude Code 指挥在本机渲染 9:16 短视频**

Storytake 是自托管的 AI 视频生成应用，把一句想法、剧本或故事转成带旁白的 9:16 竖屏短视频（YouTube Shorts/TikTok/Reels）：AI 导演规划分镜、写旁白、生成关键帧与动态、配乐并按词对齐字幕，最终渲染 MP4，全部在本机完成。规划与写作由用户本机已登录的 Codex 或 Claude Code 承担，图片/视频/音乐生成走用户自己的 fal.ai 或 Google Gemini 密钥；本地免费组件含 Kokoro/Qwen3-TTS 语音与 Whisper 字幕对齐。技术栈为 Next.js/NestJS，内嵌 MongoDB，需 Node.js 22+、pnpm 与 FFmpeg 7+。原名为 ReelMakeEasy，2026 年 12 月更名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 导演全流程：分镜、旁白、关键帧、配乐、词级字幕、MP4 渲染
- 由用户本机的 Codex 或 Claude Code 驱动，通过 skills/ 加载专用 agent 技能
- 本地语音（Kokoro/Qwen3-TTS，MLX/CUDA 自适应后端）与本地 Whisper 字幕对齐
- 多种格式：故事视频、Motion Reels、Claude 逐帧动画、Beat loops、排行榜短视频、社媒发布

## 适用场景

- 把一句话想法批量做成 YouTube Shorts/TikTok 竖屏短视频
- 在本地生成带词级字幕和旁白的解说视频，数据不出本机
- 用 Claude 逐帧动画或 Motion Reels 制作产品展示类短片
- 生成后单独改片段、旁白或字幕，不必整体重渲

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L18: Storytake is a self-hosted AI video generator. It turns a story, a script or a one-line idea into a finished, narra
> L55: Storytake needs two things: an AI that **writes and plans** the video, and a service that **makes** its pictures, c
> L137: Storytake is built to be driven by AI coding agents. Agent mode runs your own Codex or Claude Code with Storytake'

## 星数曲线

```mermaid
xychart-beta
    title "opus-pro/storytake 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-19", "2026-12-25"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-16 13 → 2026-12-25 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `013823bfa96f` · [字段定义](../../DATASET.md)*
