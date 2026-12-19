# pandeymynk/clipcutter

⭐ 33 · Python · 推送 2026-11-30 · [GitHub](https://github.com/pandeymynk/clipcutter) · [官网](https://clipcutter-nine.vercel.app) · 个人维护

**为创作者把长视频/直播自动切为带钩子与字幕的竖屏短视频**

本地运行的剪辑工具：粘贴 YouTube/Twitch/Kick 链接或本地视频，下载后通过响度峰值、聊天刷屏、 hype 词汇等信号检测高光时刻，切为 9:16 竖屏片段，生成开头钩子、逐词高亮字幕（含印地语天城文）、标题与话题标签，输出 1080×1920 MP4。转录优先用平台自带字幕，缺失时本地调用 Whisper。提供桌面安装包、Web 界面、命令行、直播实时剪辑与创作者自动追踪模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于响度、聊天记录、语音与画面信号的高光时刻检测与 0–99 病毒性评分
- 支持直播实时剪辑：分块录制并结合聊天投票打分
- 钩子文本默认模板生成，可选配置 Claude 或本地 Ollama 模型
- 支持 ~1000 站点下载（经 yt-dlp）与创作者频道自动追踪

## 适用场景

- 把直播录像自动切成适合 TikTok/Shorts/Reels 的竖屏片段
- 追踪喜欢的频道，新视频自动生成剪辑
- 为 24 小时长直播从聊天与回放图中定位高光分钟段

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Any video or stream → viral 9:16 clips, automatically.** Paste a YouTube, Twitch or Kick link. ClipCutter
> L84: 2. **Transcript** from the platform's captions, or local speech-to-text (Whisper) when there are none.
> L87: 5. **Render** with ffmpeg: hook segment + main segment + layout + caption overlay + sound + loudness.

## 星数曲线

```mermaid
xychart-beta
    title "pandeymynk/clipcutter 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 8 --> 35
    line [10, 11, 12, 24, 25, 26, 29, 30, 31, 32, 33, 32, 33, 33]
```

2026-11-20 10 → 2026-12-19 33（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `87e32be21e56` · [字段定义](../../DATASET.md)*
