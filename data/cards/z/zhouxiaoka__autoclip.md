# zhouxiaoka/autoclip

⭐ 21,461 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://zhouxiaoka.github.io/autoclip_intro/) · 个人维护 · 中文 README

**本地优先的开源 AI 视频剪辑工具：长视频一键切出短视频**

AutoClip 接收视频链接、本地文件或直播回放，自动定位精彩片段、跟踪说话人、烧录字幕、生成封面与发布文案，导出适配 TikTok、Shorts、Reels、YouTube、抖音、小红书、B 站等平台的竖版/横版切片。切片与渲染在本地运行，可用自带 API key 的云端模型，也可通过 Ollama / LM Studio + Whisper / SenseVoice 完全离线运行。提供桌面安装包（macOS Apple Silicon / Windows x64）、uvx/npx 方式的 MCP 服务（供 Claude Code、Cursor 等 agent 调用）以及 Docker Web UI 部署；MIT 许可，无订阅费用。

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

- 本地切片与渲染，支持 Ollama / LM Studio + Whisper / SenseVoice 离线运行
- MCP 服务让 Claude Code、Cursor 等 AI agent 从终端直接剪辑视频
- AI Style Cloner 从参考片段提取版式与配色为可复用模板，36 模板库
- 6 种直播回放来源（OBS/Twitch/YouTube/Kick/Discord/本地）与游戏高光检测

## 适用场景

- 把播客、访谈、课程长视频批量切成平台短视频
- 本地离线处理视频，内容不上传云端
- 让 Claude Code 等 agent 通过 MCP 在终端完成剪辑任务
- 复用爆款短视频的排版风格制作品牌模板

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L47: Drop in a link, local video, or **live stream replay** — AutoClip finds the best moments, tracks the speaker, burns
> L49: **Local-first by design:** cutting and rendering run directly on your computer with no upload queues and no monthly
> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiaoka/autoclip 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 8513 --> 22638
    line [9896, 9911, 9690, 10125, 10255, 10311, 10364, 10404, 10454, 10509, 10599, 10673, 10795, 11162, 12122, 12776, 13372, 14431, 16120, 16895, 17562, 18080, 18602, 19594, 20686, 21461]
```

2026-11-01 9,896 → 2026-12-04 21,461（+11,565）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ee1dd11f2894` · [字段定义](../../DATASET.md)*
