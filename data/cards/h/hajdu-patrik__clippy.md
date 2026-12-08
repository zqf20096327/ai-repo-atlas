# hajdu-patrik/clippy

⭐ 89 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/hajdu-patrik/clippy) · [官网](https://hajdu-patrik.github.io/clippy/) · 个人维护

**本地 AI 短视频剪辑器：长视频转竖屏字幕切片**

在本地运行的 AI 视频切片工具：输入 YouTube/TikTok/播客/直播链接，输出 9:16 竖屏切片与逐词动画字幕。流程由 yt-dlp 下载、Demucs 人声分离、Whisper 转录与对齐、本地 LLM（Qwen3-14B via Ollama）挑选高钩子片段，再经镜头检测、人脸跟踪、虚拟摄像机、响度处理渲染。提供 ChatGPT 风格聊天界面与 CLI（clippy clip），聊天中可用自然语言编辑切片并生成版本历史。默认全部本地运行，LLM 也可切换为 openrouter/claude 等云端模式。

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

- 本地 LLM（Qwen3-14B/Ollama）做片段挑选与全局重排序
- Whisper 多语言转录、MMS_FA 词级对齐与逐词字幕
- 聊天式自然语言编辑：请求转为校验后的编辑操作，支持版本与撤销
- Campaigns 功能按剪辑代理模式批量管理切片与结算

## 适用场景

- 把播客和直播批量切成带字幕的 TikTok/Shorts/Reels 竖屏切片
- 在本地处理视频素材，不经上传与订阅服务
- 通过聊天下发剪辑指令并保留可撤销的版本历史
- 按简报批量管理多个来源的切片活动与收益核算

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L20: **Clippy** turns a video, podcast or stream (YouTube, TikTok, Instagram, Twitch, Kick, Facebook…) into vertical **9
> L23: * **picks the moments with the strongest hooks** with a local LLM (Qwen3-14B through Ollama), ranked against each o
> L86: link ─► yt-dlp (≤4K SDR + Opus) ─► Demucs voice isolation ─► Whisper large-v3-turbo, the clips again with large-v3 

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/clippy 星数(近 20 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 32 --> 94
    line [37, 41, 48, 53, 55, 57, 60, 65, 68, 70, 71, 70, 73, 76, 79, 81, 85, 88, 89, 89]
```

2026-11-16 37 → 2026-12-08 89（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c75a0f6a0575` · [字段定义](../../DATASET.md)*
