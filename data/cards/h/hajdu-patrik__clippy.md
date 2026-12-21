# hajdu-patrik/clippy

⭐ 112 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/hajdu-patrik/clippy) · [官网](https://clippyai.vercel.app) · 个人维护

**本地 AI 视频切片器：长视频一键生成带字幕竖屏剪辑**

本地运行的 AI 剪辑工具：输入视频、播客或直播链接，用本地 LLM（经 Ollama 的 Qwen3-14B）挑选高吸引力片段，结合 Whisper 转录、人脸跟踪虚拟摄像机、逐词动画字幕与响度处理，输出 9:16 竖屏剪辑。以聊天应用与 CLI 两种形式提供，剪辑编辑通过自然语言对话完成，支持活动与批量剪辑工作流。默认本地运行，也可切换 OpenRouter、Claude 等云端 LLM；推荐 NVIDIA RTX GPU，也可在 CPU 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 挑选片段并全局排序，配合说话人跟踪虚拟摄像机
- Whisper 多语言转录与逐词动画字幕，字幕可翻译
- 聊天式编辑：自然语言请求转为经过验证的剪辑操作，带撤销
- 支持手机/平板通过局域网配对访问

## 适用场景

- 把播客和直播切成短视频平台可发的竖屏片段
- 运营剪辑活动，追踪多个剪辑者的发布效果
- 用自己的素材视频生成带品牌元素的剪辑

## 场景标签

`视频生成` `语音识别` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L20: **Clippy** turns a video, podcast or stream (YouTube, TikTok, Instagram, Twitch, Kick, Facebook…) into vertical **9
> L23: * **picks the moments with the strongest hooks** with a local LLM (Qwen3-14B through Ollama), ranked against each o
> L86: link ─► yt-dlp (≤4K SDR + Opus) ─► Demucs voice isolation ─► Whisper large-v3-turbo, the clips again with large-v3 

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/clippy 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 52 --> 117
    line [57, 60, 65, 68, 70, 71, 70, 73, 76, 79, 81, 85, 88, 89, 92, 99, 97, 99, 100, 103, 104, 105, 107, 111, 112, 112]
```

2026-11-22 57 → 2026-12-21 112（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5ae21a793e1b` · [字段定义](../../DATASET.md)*
