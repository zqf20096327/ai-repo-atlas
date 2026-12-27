# hajdu-patrik/clippy

⭐ 116 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/hajdu-patrik/clippy) · [官网](https://clippyai.vercel.app) · 个人维护

**本地 AI 视频剪辑工具：长视频一键生成带字幕的竖版短视频**

Clippy 是一个在本机运行的 AI 视频切片器：用户粘贴 YouTube/TikTok/Twitch 等链接，流水线依次完成下载、Demucs 人声分离、Whisper 转录与词级对齐、本地 LLM（默认 Qwen3-14B，经 Ollama）挑选高吸引片段、智能剪辑、镜头/人脸跟踪的 9:16 构图、逐词动画字幕与响度处理。提供聊天 Web 应用、CLI 命令与手机局域网配对访问。支持 4 种可切换的 LLM 模式与多语言转录字幕。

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

- 本地 LLM（Qwen3-14B/Ollama）选段并与全局重排
- Whisper large-v3 系列转录、MMS_FA 词级对齐生成逐词动画字幕
- 镜头检测+人脸跟踪+活跃说话人识别的虚拟摄像机 9:16 构图
- 聊天式编辑：自然语言转为经校验的编辑操作，支持版本与撤销

## 适用场景

- 把播客长节目切成多条带字幕的竖版短视频
- 从直播录像中自动截取精彩反应片段
- 为短视频批量生成发布文案与标签
- 通过对话对已生成片段追加贴纸、音乐、文字等编辑

## 场景标签

`AI 写作` `语音识别` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L20: **Clippy** is a free, open-source AI video clipper that runs on your own computer. It turns long videos and streams
> L87: link ─► yt-dlp (≤4K SDR + Opus) ─► Demucs voice isolation ─► Whisper large-v3-turbo, the clips again with large-v3 
> L96: |**Chat agent**|understands requests in plain words and turns them into jobs: generate, more clips, edit clips (wit

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/clippy 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 66 --> 121
    line [71, 70, 73, 76, 79, 81, 85, 88, 89, 92, 99, 97, 99, 100, 103, 104, 105, 107, 111, 112, 114, 117, 116, 116]
```

2026-11-28 71 → 2026-12-27 116（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `deb2da95aefa` · [字段定义](../../DATASET.md)*
