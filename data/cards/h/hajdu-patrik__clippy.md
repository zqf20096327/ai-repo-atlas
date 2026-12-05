# hajdu-patrik/clippy

⭐ 85 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/hajdu-patrik/clippy) · [官网](https://hajdu-patrik.github.io/clippy/) · 个人维护

**本地运行的 AI 视频切片工具：长视频自动转 9:16 短视频**

Clippy 是一个本地运行的开源视频切片工具：输入 YouTube、TikTok、Twitch 等平台的长视频、播客或直播链接，输出带逐字动画字幕的竖屏 9:16 短视频。流程为 yt-dlp 下载、Demucs 人声分离、Whisper 转录、本地 LLM（默认 Qwen3-14B/Ollama）挑选高光片段，再做镜头检测、人脸追踪、虚拟摄像机取景与音频母带处理。提供 ChatGPT 风格的 Web 聊天界面（FastAPI）与 CLI，用户可用自然语言追加剪辑指令；本地 LLM 可切换 ollama、openrouter、claude 等模式。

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

- 本地 LLM（Qwen3-14B 经 Ollama）挑选片段并做全局排序
- Whisper 按视频原语言转录并生成逐字动画字幕
- 聊天代理把自然语言请求转为剪辑操作，含版本历史与一键撤销
- 提供 Campaigns 管理切片投放活动并读取公开播放量

## 适用场景

- 把播客切成带字幕的竖屏短视频发布到 TikTok/Shorts/Reels
- 从直播录像中剪出高光集锦
- 用聊天指令给切片加 logo、音乐、文字等后期元素
- 管理多个客户的切片投放与效果结算

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L20: **Clippy** turns a video, podcast or stream (YouTube, TikTok, Instagram, Twitch, Kick, Facebook…) into vertical **9
> L23: * **picks the moments with the strongest hooks** with a local LLM (Qwen3-14B through Ollama), ranked against each o
> L67: |`clippy llm [mode]`|show or change the AI (`ollama`, `openrouter`, `claude`, `codex`, `none`); `--model`, `--test`

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/clippy 星数(近 17 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 33 --> 89
    line [37, 41, 48, 53, 55, 57, 60, 65, 68, 70, 71, 70, 73, 76, 79, 81, 85]
```

2026-11-16 37 → 2026-12-05 85（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c561b4edb562` · [字段定义](../../DATASET.md)*
