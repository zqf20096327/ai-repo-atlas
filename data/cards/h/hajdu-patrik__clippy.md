# hajdu-patrik/clippy

⭐ 105 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/hajdu-patrik/clippy) · [官网](https://clippyai.vercel.app) · 个人维护

**给内容创作者的本地 AI 视频切片工具：链接进竖屏短视频出**

Clippy 将视频、播客或直播链接（YouTube、Twitch、TikTok 等）在本机处理为带字幕的 9:16 竖屏片段：本地 LLM（Ollama 运行 Qwen3-14B）挑选高吸引力时刻，Whisper 转录生成逐词动画字幕，虚拟相机做镜头检测与人脸跟踪，并按 −14 LUFS 调音。提供聊天式 Web 应用与 CLI 两种入口，可在聊天中用自然语言编辑片段。依赖 NVIDIA 12-16 GB VRAM（推荐），也可在 CPU 运行；界面仅英文。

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

- 本地 LLM（Qwen3-14B via Ollama）挑选并排序片段时刻
- Whisper 转录驱动逐词动画字幕，支持多语言视频
- 虚拟相机：镜头检测、人脸跟踪、活跃说话人识别
- 聊天式自然语言编辑，每次修改生成新版本并可撤销

## 适用场景

- 把播客和直播自动切成带字幕的竖屏短视频
- 发布 TikTok/Shorts/Reels 时生成配套帖文文案
- 用自然语言对已生成的片段做剪辑修改
- 本地处理视频，不上传、无订阅

## 场景标签

`AI 写作` `语音识别` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L20: **Clippy** turns a video, podcast or stream (YouTube, TikTok, Instagram, Twitch, Kick, Facebook…) into vertical **9
> L23: * **picks the moments with the strongest hooks** with a local LLM (Qwen3-14B through Ollama), ranked against each o
> L86: link ─► yt-dlp (≤4K SDR + Opus) ─► Demucs voice isolation ─► Whisper large-v3-turbo, the clips again with large-v3 

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/clippy 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 35 --> 111
    line [41, 48, 53, 55, 57, 60, 65, 68, 70, 71, 70, 73, 76, 79, 81, 85, 88, 89, 92, 99, 97, 99, 100, 103, 104, 105]
```

2026-11-18 41 → 2026-12-17 105（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4cd306b35626` · [字段定义](../../DATASET.md)*
