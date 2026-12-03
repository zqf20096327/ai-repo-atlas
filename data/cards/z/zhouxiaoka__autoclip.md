# zhouxiaoka/autoclip

⭐ 20,686 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://zhouxiaoka.github.io/autoclip_intro/) · 个人维护 · 中文 README

**面向内容创作者的本地优先长视频自动剪辑成短视频工具**

开源桌面工具，将链接、本地视频或直播回放自动切成短视频：检测高光片段、跟踪说话人、烧录字幕、生成封面与发布文案，导出适配 TikTok/Shorts/Reels/抖音/小红书/B站。本地切割与渲染，不上传完整视频；可自带 API key 使用云端模型，也可用 Ollama/LM Studio + Whisper/SenseVoice 完全离线。提供桌面安装包（Apple Silicon/Windows）、CLI/MCP 服务器及 Docker 部署三种运行方式，MIT 许可、无订阅。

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

- 高光片段检测、说话人跟踪、字幕烧录、封面与文案生成一体化流水线
- MCP 服务器支持 Claude Code、Cursor 等 AI agent 直接调用剪辑能力
- AI Style Cloner：从参考短视频提取字体/配色/动效为可复用模板包
- 支持 OBS WebSocket 自动捕获与 6 种直播回放源导入

## 适用场景

- 把播客和访谈长视频一键剪成多个平台竖版短视频
- 游戏直播结束后自动截取高光片段并加字幕发布
- 在本地离线环境下处理视频，不依赖云端服务

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 
> L53: **Local-first by design:** cutting and rendering run directly on your computer with no upload queues and no monthly

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiaoka/autoclip 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 8591 --> 21785
    line [9874, 9896, 9911, 9690, 10125, 10255, 10311, 10364, 10404, 10454, 10509, 10599, 10673, 10795, 11162, 12122, 12776, 13372, 14431, 16120, 16895, 17562, 18080, 18602, 19594, 20686]
```

2026-10-31 9,874 → 2026-12-03 20,686（+10,812）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `01ce450d6c8e` · [字段定义](../../DATASET.md)*
