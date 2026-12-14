# utkualsir/sharkyclips

⭐ 46 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/utkualsir/sharkyclips) · [官网](https://utkualsir.github.io/sharkyclips-site/) · 个人维护

**给主播的本地 AI 切片工具：从 VOD 自动剪出短视频并发布**

SharkyClips 在本地处理 Twitch/YouTube/Kick VOD 或任意视频文件：用 faster-whisper 转录、分析音量/笑声/聊天弹幕/游戏 HUD 找出高光时刻，自动剪成 9:16 竖版切片，做脏话消音、生成标题与描述，一键发布到 YouTube Shorts、TikTok 和 Instagram Reels。React Web UI 配本地 FastAPI 服务，任务队列分 GPU/CPU/IO 通道运行，语言模型经 Ollama 本地运行（Qwen 3.5）。MIT 许可，Windows/macOS 一键安装脚本，无需 GPU（Windows 10/11 64 位 8GB RAM 即可）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 转录、高光检测、语言模型与渲染全部本地运行，无遥测
- 12 种语言界面、语音识别与字幕（含右到左阿拉伯语）
- 发布时按平台限制生成各平台标题，支持定时与重试
- 读取 Delta Force 和 League of Legends 的 HUD 事件保证击杀片段完整

## 适用场景

- 直播结束后自动从 VOD 剪出高光切片
- 一键把竖版切片发布到 YouTube/TikTok/Reels
- 自动给切片消音脏话并生成标题描述

## 场景标签

`语音识别` `图像视频处理` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L36:  🔒 Free &amp; local Whisper, the language model, highlight detection and rendering run on your GPU or CPU. MIT-lice
> L81: |Language model|Ollama with Qwen 3.5 (4B / 9B, picked from your VRAM), structured JSON output|
> L172: account, no cloud service, no paid API and no telemetry. Transcription (Whisper), the language model (Qwen 3.5 via

## 星数曲线

```mermaid
xychart-beta
    title "utkualsir/sharkyclips 星数(近 18 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 1 --> 50
    line [5, 9, 15, 20, 23, 24, 28, 32, 37, 38, 40, 41, 42, 43, 44, 45, 46, 46]
```

2026-11-16 5 → 2026-12-14 46（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `119b481482e3` · [字段定义](../../DATASET.md)*
