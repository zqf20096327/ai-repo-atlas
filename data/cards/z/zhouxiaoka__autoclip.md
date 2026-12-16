# zhouxiaoka/autoclip

⭐ 24,215 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://autoclip.tv/) · 个人维护 · 中文 README

**本地优先的 AI 长视频自动剪成短视频桌面工具**

开源桌面工具（MIT），将链接、本地视频或直播回放中的长视频自动剪成适配 TikTok/Shorts/Reels/抖音/小红书/B站 的短视频，流程覆盖找高潮片段、说话人跟踪、9:16 重构图、烧录字幕、封面生成与发布文案、发布排期；支持 Style Cloner 复用字幕样式。剪切与渲染在本机完成，LLM 可用自带 API key 或以 Ollama/LM Studio + Whisper/SenseVoice 完全离线运行；另提供 CLI/MCP 供 AI 编码 agent 调用与 Docker/Web 自托管形态。桌面安装包限 Apple Silicon macOS 与 Windows 10/11 x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个链接/本地文件/直播回放一键出片，含字幕、封面、发布文案与排期日历
- 本地优先：切割渲染在本机运行，可 Ollama/LM Studio + Whisper/SenseVoice 完全离线
- 提供 MCP server 与 CLI，供 Claude Code、Cursor、Codex 等 agent 直接调用
- 桌面应用、CLI/MCP、Docker/Web 三种安装运行形态，支持 20 种语言界面

## 适用场景

- 把播客、访谈、课程长视频批量剪成竖版短视频发布
- 直播回放自动生成高光切片并排期发布
- 在无网络/无订阅环境下离线完成切片与字幕
- 让 AI 编码 agent 通过 MCP 从终端直接执行剪辑任务

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 
> L26: **Local-first by design:** cutting and rendering run directly on your computer with no upload queues and no monthly

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiaoka/autoclip 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 9238 --> 25576
    line [10599, 10673, 10795, 11162, 12122, 12776, 13372, 14431, 16120, 16895, 17562, 18080, 18602, 19594, 20686, 21461, 22062, 22331, 22622, 23075, 23621, 23785, 23864, 23982, 24101, 24215]
```

2026-11-17 10,599 → 2026-12-16 24,215（+13,616）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `6e9fda19b59b` · [字段定义](../../DATASET.md)*
