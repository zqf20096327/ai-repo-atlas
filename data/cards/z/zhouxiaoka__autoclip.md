# zhouxiaoka/autoclip

⭐ 24,281 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://autoclip.tv/) · 个人维护 · 中文 README

**面向内容创作者的本地 AI 长视频剪辑工具，一键产出短视频**

开源桌面工具，将播客、访谈、课程、直播回放等长视频自动剪成适配抖音、小红书、TikTok、Reels、YouTube Shorts、Bilibili 的短视频，流程覆盖选段、转写/读取 SRT、智能重构 9:16 画面、烧录字幕、生成封面与发布文案，并提供发布日历排期。本地优先：切割与渲染在本机完成，可自带 API key 或用 Ollama/LM Studio+Whisper/SenseVoice 完全离线运行。提供桌面安装包、CLI/MCP（uvx autoclip-mcp）与 Docker/Web 三种使用方式，支持 Style Cloner 复用字幕样式。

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

- 本地优先切割渲染，可用 Ollama/LM Studio + Whisper/SenseVoice 离线运行
- MCP 服务器让 Claude Code、Cursor 等 AI agent 从终端调用剪辑能力
- 支持直播回放导入与 OBS 连接，覆盖多平台短视频导出
- Style Cloner 依据参考视频复用字幕样式，附发布日历排期

## 适用场景

- 把两三个小时的播客访谈自动剪成多条竖屏短视频
- 为直播精彩片段批量生成字幕、封面和发布文案
- 完全离线处理视频，不上传素材

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 
> L26: **Local-first by design:** cutting and rendering run directly on your computer with no upload queues and no monthly
> L184: |**AI agents / CLI / MCP**|`uvx autoclip-mcp` or `npx skills add zhouxiaoka/autoclip`|Python 3.10+ (3.11 recommend

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiaoka/autoclip 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 9313 --> 25641
    line [10673, 10795, 11162, 12122, 12776, 13372, 14431, 16120, 16895, 17562, 18080, 18602, 19594, 20686, 21461, 22062, 22331, 22622, 23075, 23621, 23785, 23864, 23982, 24101, 24215, 24281]
```

2026-11-18 10,673 → 2026-12-17 24,281（+13,608）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7e0fc6008e3e` · [字段定义](../../DATASET.md)*
