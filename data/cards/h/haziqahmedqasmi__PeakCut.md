# haziqahmedqasmi/PeakCut

⭐ 2,370 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/haziqahmedqasmi/PeakCut) · [官网](https://peakcut.live) · 个人维护

**自媒体创作者：把长视频/直播自动剪成带字幕的 9:16 短视频**

自托管的开源视频剪辑工具：粘贴 YouTube/Twitch/Kick 链接或上传文件，转录音频后由 AI 选取值得剪辑的片段，切成 9:16 竖屏并逐字加字幕，可自动发布到 YouTube、Instagram、TikTok 等平台；直播时可边录边按响度、聊天活动与转写内容实时剪辑。需 Python 3.10+ 与 ffmpeg，语音转写在本地运行（首次下载约 480 MB 模型）；AI 摘选需自备 API key，无 key 则不出片。另有托管版 peakcut.live。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 选取片段并生成三种样式逐字字幕的 9:16 剪辑
- 直播滚动缓冲实时剪辑（响度、聊天活动、转写综合判断）
- 支持 Gemini/OpenAI/Claude/Ollama 等多种 AI 服务与本地模型
- 注册自己的开发者应用后可排队/自动发布到 6 个平台

## 适用场景

- 把播客或长视频批量剪成 Shorts/Reels/TikTok 短视频
- 直播进行中自动截取高光片段
- 为多位创作者分工作区管理剪辑与发布规则

## 场景标签

`图像视频处理` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Paste a YouTube, Twitch or Kick link (or upload a file) and PeakCut finds the moments worth clipping, cuts them to
> L46: - **Clips from any video.** Transcribes the audio, asks an AI which moments would hold a stranger's attention, and
> L55: - **Your own AI.** Gemini, OpenAI, Grok, Groq, OpenRouter, Claude, a local model through Ollama, or anything that

## 星数曲线

```mermaid
xychart-beta
    title "haziqahmedqasmi/PeakCut 星数(近 14 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2191 --> 2386
    line [2207, 2244, 2263, 2290, 2299, 2310, 2311, 2323, 2333, 2340, 2350, 2353, 2362, 2370]
```

2026-12-06 2,207 → 2026-12-22 2,370（+163）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f1b7b5a77e02` · [字段定义](../../DATASET.md)*
