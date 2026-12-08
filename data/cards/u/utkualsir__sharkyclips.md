# utkualsir/sharkyclips

⭐ 44 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/utkualsir/sharkyclips) · [官网](https://utkualsir.github.io/sharkyclips-site/) · 个人维护

**主播本地自动剪辑工具：从直播 VOD 找高光并发布短视频**

面向主播的本地桌面应用：读取 Twitch、YouTube、Kick 的 VOD 或本地视频文件，用本地 Whisper 转写、信号分析与游戏 HUD 识别检测高光时刻，剪出 9:16 竖版片段，对 11 种语言的脏话消音，用本地语言模型（经 Ollama 运行 Qwen）打分并生成标题、描述与字幕，一键发布到 YouTube Shorts、TikTok 与 Instagram Reels。全部计算在本机 GPU/CPU 运行，支持 Easy/Pro 两种模式、渲染队列与 Telegram 审批。提供 Windows 安装包与 macOS 安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Whisper 转写 + Ollama 运行 Qwen 生成标题/评分/描述，全流程离线
- 读取 Delta Force 与 League of Legends 的游戏 HUD 事件定位高光
- 一次发布到 YouTube Shorts、TikTok、Instagram Reels，含各平台字数限制与定时
- 11 种语言界面与字幕，渲染后二次听检脏话并拦截不合格片段

## 适用场景

- 直播结束后自动从 VOD 剪出可发布的 Shorts
- 剪辑时自动消音并做本地字幕翻译
- 通过 Telegram 在手机上审批并排期上传片段

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L36:  🔒 Free &amp; local Whisper, the language model, highlight detection and rendering run on your GPU or CPU. MIT-lice
> L81: |Language model|Ollama with Qwen 3.5 (4B / 9B, picked from your VRAM), structured JSON output|
> L172: account, no cloud service, no paid API and no telemetry. Transcription (Whisper), the language model (Qwen 3.5 via

## 星数曲线

```mermaid
xychart-beta
    title "utkualsir/sharkyclips 星数(近 16 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2 --> 47
    line [5, 9, 15, 20, 23, 24, 28, 32, 37, 38, 40, 41, 42, 43, 44, 44]
```

2026-11-16 5 → 2026-12-08 44（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `be83069dff29` · [字段定义](../../DATASET.md)*
