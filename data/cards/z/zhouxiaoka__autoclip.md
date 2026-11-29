# zhouxiaoka/autoclip

⭐ 18,080 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://zhouxiaoka.github.io/autoclip_intro/) · 个人维护 · 中文 README

**本地优先的 AI 长视频自动剪辑桌面工具，一键生成短视频**

开源（MIT）桌面工具与 CLI/MCP 服务，输入视频链接、本地文件或直播回放，自动挑选高光片段、跟随说话人重新取景、烧录字幕、生成封面与发布文案，导出适配 TikTok/Shorts/Reels/抖音/小红书/B站等平台的短视频。剪切与渲染在本机执行；LLM/ASR 可自带 API key 走云端，也可用 Ollama/LM Studio + Whisper/SenseVoice 完全离线运行。提供 Windows/macOS 安装包、uvx/npx CLI、Docker 自托管 Web UI 三种使用方式。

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

- 本地优先：剪切与渲染在用户机器上完成，无上传队列与订阅费
- 内置 MCP server，可被 Claude Code、Cursor 等 AI 编码代理直接调用剪辑
- 支持 OBS WebSocket、Twitch、YouTube、Kick、Discord 等 6 种直播回放来源
- 20 种语言的桌面 UI 与文档，含阿拉伯语 RTL

## 适用场景

- 把播客、访谈、课程长视频批量剪成多平台短视频
- 直播结束后自动截取游戏高光片段
- 在无网环境用本地模型离线完成剪辑与字幕
- 通过终端 AI agent 一句话完成视频剪辑流程

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 
> L47: Drop in a link, local video, or **live stream replay** — AutoClip finds the best moments, tracks the speaker, burns
> L193: Let AI coding agents clip videos directly from your terminal (`claude mcp add autoclip -- uvx autoclip-mcp`). Full

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiaoka/autoclip 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 8851 --> 18919
    line [9755, 9781, 9820, 9856, 9874, 9896, 9911, 9690, 10125, 10255, 10311, 10364, 10404, 10454, 10509, 10599, 10673, 10795, 11162, 12122, 12776, 13372, 14431, 16120, 16895, 17562, 18080]
```

2026-10-27 9,755 → 2026-11-29 18,080（+8,325）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0d9f633a2181` · [字段定义](../../DATASET.md)*
