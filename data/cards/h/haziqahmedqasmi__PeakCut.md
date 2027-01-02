# haziqahmedqasmi/PeakCut

⭐ 2,432 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/haziqahmedqasmi/PeakCut) · [官网](https://peakcut.live) · 个人维护

**自托管 AI 工具：把长视频与直播切成带字幕竖版短片**

自托管的开源视频切片应用：输入 YouTube/Twitch/Kick 链接或本地文件，在本机转写音频后由 AI 挑选片段，裁成 9:16 并添加逐词字幕与 hook，可按队列或自动发布到多个社交平台。直播场景下将流录入滚动缓冲，结合响度、聊天活跃度与转写实时切片，可选批量帧审查模式。支持 23 种字幕样式、英语/阿拉伯语/俄语语音识别。需要 Python 3.10+、ffmpeg 与自备的 AI key，无 AI key 则无法产出切片。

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

- AI 选段并渲染逐词字幕，23 种内置样式加自定义样式
- 直播录制滚动缓冲实时切片，可用响度、聊天与转写触发
- 支持 Gemini/OpenAI/Claude/Ollama 等多种 AI 服务及 OpenAI 兼容地址
- 语音转写在本机运行，音频不离开本机

## 适用场景

- 把播客或长视频批量切成可发布的竖版短片
- 直播进行中自动截取高光片段
- 多创作者工作区管理频道、切片设置与发布规则
- 本地模型（Ollama/LM Studio）离线生成切片

## 场景标签

`图像视频处理` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L10: Paste a YouTube, Twitch or Kick link (or upload a file) and PeakCut finds the moments worth clipping, cuts them to
> L46: - **Clips from any video.** Transcribes the audio, asks an AI which moments would hold a stranger's attention, and
> L62: - **Your own AI.** Gemini, OpenAI, Grok, Groq, OpenRouter, Claude, a local model through Ollama, or anything that

## 星数曲线

```mermaid
xychart-beta
    title "haziqahmedqasmi/PeakCut 星数(近 24 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2185 --> 2454
    line [2207, 2244, 2263, 2290, 2299, 2310, 2311, 2323, 2333, 2340, 2350, 2353, 2362, 2370, 2375, 2382, 2388, 2394, 2403, 2409, 2419, 2425, 2432, 2432]
```

2026-12-06 2,207 → 2027-01-02 2,432（+225）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `a4fd129a40f7` · [字段定义](../../DATASET.md)*
