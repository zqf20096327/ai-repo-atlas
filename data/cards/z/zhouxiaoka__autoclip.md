# zhouxiaoka/autoclip

⭐ 22,622 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://autoclip.tv/) · 个人维护 · 中文 README

**给创作者的本地 AI 长视频自动剪辑工具，一键生成短视频与文案**

开源桌面工具，输入视频链接、本地文件或直播回放，自动选取精彩片段、跟踪说话人、烧录字幕、生成封面与发布文案，输出适配抖音、小红书、TikTok、Reels、Shorts 等平台的短视频。剪辑与渲染在本机完成；分析可用云端 API（自带 key）或本地 Ollama/LM Studio + Whisper/SenseVoice 完全离线运行。提供桌面安装包、CLI/MCP（供 Claude Code 等 agent 调用）与 Docker/Web 三种使用方式，MIT 许可、支持 20 种语言界面。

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

- 本地优先：剪辑与渲染在本机完成，无上传队列、无订阅费
- AI Style Cloner：从参考短视频提取版式/配色/动效生成可复用模板包
- 6 种直播回放来源（OBS/Twitch/YouTube/Kick/Discord/本地录制）
- MCP server 使 AI coding agent 可直接调用剪辑能力

## 适用场景

- 把播客和访谈长视频批量剪成多平台短视频
- 直播结束后自动截取游戏高光片段
- 给 AI agent 配 MCP 让其代为完成剪辑流程
- 离线环境下用本地模型处理视频不出网

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 
> L49: **Local-first by design:** cutting and rendering run directly on your computer with no upload queues and no monthly
> L204: Let AI coding agents clip videos directly from your terminal (`claude mcp add autoclip -- uvx autoclip-mcp`). Full

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiaoka/autoclip 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 8876 --> 23871
    line [10125, 10255, 10311, 10364, 10404, 10454, 10509, 10599, 10673, 10795, 11162, 12122, 12776, 13372, 14431, 16120, 16895, 17562, 18080, 18602, 19594, 20686, 21461, 22062, 22331, 22622, 22622]
```

2026-11-08 10,125 → 2026-12-08 22,622（+12,497）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8ae20733ed50` · [字段定义](../../DATASET.md)*
