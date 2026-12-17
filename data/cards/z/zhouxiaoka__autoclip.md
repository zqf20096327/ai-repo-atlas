# zhouxiaoka/autoclip

⭐ 24,429 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://autoclip.tv/) · 个人维护 · 中文 README

**给内容创作者的开源本地视频切片工具，长视频一键出短视频**

桌面端 AI 视频剪辑工具：输入链接、本地文件或直播回放，自动找高光片段、追踪说话人、烧录字幕、生成封面与发布文案，导出适配 TikTok/Shorts/Reels/抖音/小红书/B站 的成品短视频。本地优先，切割与渲染在本机执行；可自带云 API key，也可用 Ollama/LM Studio + Whisper/SenseVoice 完全离线运行。另提供 CLI 与 MCP server（uvx autoclip-mcp）供 AI 编码代理调用，以及 Docker Web 部署，MIT 许可。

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

- 本地优先：切割渲染在本机运行，无上传队列与订阅费
- 支持 100% 离线：Ollama/LM Studio + Whisper/SenseVoice
- 内置 MCP server，供 Claude Code/Cursor 等代理直接调用
- Style Cloner 参考视频复刻字幕样式，附发布日历排期

## 适用场景

- 把播客/访谈/课程剪成竖屏短视频发布到抖音和小红书
- 游戏直播回放自动切高光并生成字幕
- 通过 MCP 让终端里的 AI 代理代为执行切片任务
- 多语言翻译字幕触达第二受众

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 
> L28: **Local-first by design:** cutting and rendering run directly on your computer with no upload queues and no monthly
> L199: ### 2. CLI &amp; MCP (Claude Code, Cursor, Codex, OpenCode &amp; scripts)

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `eed8be478a04` · [字段定义](../../DATASET.md)*
