# zhouxiaoka/autoclip

⭐ 23,864 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://autoclip.tv/) · 个人维护 · 中文 README

**开源 AI 视频剪辑桌面工具：长视频一键剪成多平台短视频**

将视频链接、本地文件或直播回放自动剪成短视频：识别精彩片段、跟踪说话人、烧录字幕、生成封面与发布文案，导出适配 TikTok/Shorts/Reels/YouTube/抖音/小红书/Bilibili 的成片。切割与渲染在本地完成，无上传与订阅费；LLM 可自带 API key，也可配合 Ollama/LM Studio + Whisper/SenseVoice 全离线运行。提供桌面安装包（Apple Silicon macOS/Windows x64）、uvx/pip 安装的 CLI 与 MCP server、Docker/Web 三种形态，并内置 36 个模板与 AI 风格克隆功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地切割渲染，支持自带 key 或 Ollama/LM Studio + Whisper/SenseVoice 全离线运行
- 内置 MCP server（uvx autoclip-mcp），供 Claude Code/Cursor 等 AI agent 在终端调用剪辑
- AI 风格克隆：从参考短视频提取排版/配色/动效生成可复用模板包
- 6 种直播回放来源（OBS/Twitch/YouTube/Kick/Discord/本地录制）与游戏高光检测

## 适用场景

- 把播客、访谈、课程长视频批量剪成抖音/Shorts 短视频
- 直播结束后自动从 OBS/Twitch 回放切出高光片段
- 让 Claude Code 等 AI agent 通过 MCP 在终端直接完成剪辑任务
- 为不同社交平台一键复用已生成的成片

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 
> L47: Drop in a link, local video, or **live stream replay** — AutoClip finds the best moments, tracks the speaker, burns
> L49: **Local-first by design:** cutting and rendering run directly on your computer with no upload queues and no monthly

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiaoka/autoclip 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 9066 --> 25123
    line [10404, 10454, 10509, 10599, 10673, 10795, 11162, 12122, 12776, 13372, 14431, 16120, 16895, 17562, 18080, 18602, 19594, 20686, 21461, 22062, 22331, 22622, 23075, 23621, 23785]
```

2026-11-13 10,404 → 2026-12-12 23,785（+13,381）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `20d8fe794a4c` · [字段定义](../../DATASET.md)*
