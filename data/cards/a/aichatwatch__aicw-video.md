# aichatwatch/aicw-video

⭐ 14 · TypeScript · MIT · 推送 2026-11-13 · [GitHub](https://github.com/aichatwatch/aicw-video) · [官网](https://aichatwatch.com/aicw-video/?utm_source=github) · 个人维护

**将人物访谈视频处理为带字幕的隐私合规社交短片的本地工具**

开源 AI agent 与独立应用，把人工访谈视频编辑为带字幕、注重隐私的社交短片：本地转录语音生成字幕、检测人脸并模糊或 emoji 遮挡、用合成配音替换原声、生成侧边插图，并用 AI 场景分析推荐适合社交媒体的片段区间，可导出 TikTok/Reels/Shorts 等多种格式。核心处理在本地运行（whisper.cpp 转录、tensorflow 人脸检测），AI 场景分析可选接入 Claude Code、Codex 或本地 Ollama。目前仅支持 macOS，配音功能为 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地转录生成字幕并渲染进视频（whisper.cpp + ffmpeg/libass）
- 本地人脸检测支持模糊或 emoji 遮挡，配合合成配音实现隐私保护
- 提供本地 stdio MCP 服务器与打包 Claude Skill，可被 Claude Code/Codex/ChatGPT 调用
- 导出 TikTok、Instagram Reels、YouTube Shorts、LinkedIn 等多种 MP4 格式

## 适用场景

- 把访谈视频剪成社交平台短片并自动加字幕
- 发布人物出镜视频前对人脸和原声做隐私处理
- 用 AI 推荐的片段区间快速筛选适合短视频的高光时段

## 场景标签

`语音识别` `人脸识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: AICW Video is an open-source AI agent and standalone app for editing human
> L13: - **Auto-generate captions** Transcribes speech locally, previews captions, and renders them into the final video.
> L183: AICW Video is processing **locally** the following:

## 星数曲线

```mermaid
xychart-beta
    title "aichatwatch/aicw-video 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1975006514b8` · [字段定义](../../DATASET.md)*
