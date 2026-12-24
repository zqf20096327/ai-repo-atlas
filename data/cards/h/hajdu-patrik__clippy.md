# hajdu-patrik/clippy

⭐ 114 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/hajdu-patrik/clippy) · [官网](https://clippyai.vercel.app) · 个人维护

**本地运行的 AI 视频切片工具：长视频转 9:16 字符短视频**

Clippy 把 YouTube、TikTok、Twitch 等平台的视频、播客或直播流转为带逐词动画字幕的 9:16 竖版短片，全部在本地计算机上处理，无需订阅与上传。流程为：yt-dlp 下载、Demucs 人声分离、Whisper 转录、本地 LLM（经 Ollama 运行的 Qwen3-14B）挑选片段并重排、虚拟镜头跟踪说话者、音频响度归一到 −14 LUFS。提供聊天式 Web 应用与 CLI 两种入口，用自然语言对片段做进一步剪辑；推荐 NVIDIA GPU（12-16 GB VRAM），也可在 CPU 上运行。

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

- 本地 LLM（Qwen3-14B via Ollama）挑选高吸引力时刻并全局重排
- Whisper 转录 + MMS_FA 词级对齐生成逐词动画字幕
- 镜头检测、YuNet 人脸与活跃说话者跟踪驱动的虚拟取景
- 聊天 agent 将自然语言请求转为经过校验的剪辑操作，支持版本与撤销

## 适用场景

- 把播客和直播录像批量切成短视频发布到 TikTok/Shorts/Reels
- 在本地离线处理视频，不经云端上传
- 通过对话对生成的片段做追加剪辑（加文字、改格式、变速等）
- 按代理商模式管理多个客户的切片投放与浏览量结算

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L20: **Clippy** turns a video, podcast or stream (YouTube, TikTok, Instagram, Twitch, Kick, Facebook…) into vertical **9
> L23: * **picks the moments with the strongest hooks** with a local LLM (Qwen3-14B through Ollama), ranked against each o
> L86: link ─► yt-dlp (≤4K SDR + Opus) ─► Demucs voice isolation ─► Whisper large-v3-turbo, the clips again with large-v3 

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/clippy 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 61 --> 118
    line [65, 68, 70, 71, 70, 73, 76, 79, 81, 85, 88, 89, 92, 99, 97, 99, 100, 103, 104, 105, 107, 111, 112, 114, 114]
```

2026-11-25 65 → 2026-12-24 114（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5c2d5d558410` · [字段定义](../../DATASET.md)*
