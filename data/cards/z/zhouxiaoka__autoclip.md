# zhouxiaoka/autoclip

⭐ 24,501 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://autoclip.tv/) · 个人维护 · 中文 README

**开源本地优先的 AI 长视频切片工具，一键生成可发布短视频**

AutoClip 是 MIT 许可的 AI 视频剪辑桌面工具：输入视频链接、本地文件或直播回放，自动选取片段、追踪说话人、烧录字幕、生成封面与发布文案，导出适配 TikTok、Shorts、Reels、抖音、小红书、B 站等平台的成片。剪辑与渲染在本地完成，无上传队列与订阅费；LLM 调用自带 API key 或配合 Ollama/LM Studio + Whisper/SenseVoice 完全离线运行。提供桌面安装包、uvx/pip 的 MCP/CLI 模式（供 Claude Code、Cursor 等代理调用）、Docker/Web 三种运行方式，支持 20 种语言界面与 100+ 字幕样式。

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

- 粘贴链接/本地文件/直播回放自动切成短视频，含字幕、封面与文案
- 本地优先：剪辑渲染在本机完成，可用 Ollama/LM Studio + Whisper/SenseVoice 离线运行
- MCP server 供 Claude Code/Cursor 等 AI 代理从终端调用剪辑能力
- 100+ 字幕样式库、Style Cloner 风格克隆与发布日历排期

## 适用场景

- 把播客、访谈、课程长视频批量切成多平台短视频
- 为直播回放快速生成高光切片并排期发布
- 通过 MCP 让 AI 编码代理在终端完成视频剪辑任务
- 无订阅费离线环境下本地处理视频切片

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 
> L26: Drop in a link, local video, or **live stream replay** — AutoClip finds the best moments, tracks the speaker, burns
> L28: **Local-first by design:** cutting and rendering run directly on your computer with no upload queues and no monthly

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiaoka/autoclip 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 9432 --> 25792
    line [10795, 11162, 12122, 12776, 13372, 14431, 16120, 16895, 17562, 18080, 18602, 19594, 20686, 21461, 22062, 22331, 22622, 23075, 23621, 23785, 23864, 23982, 24101, 24215, 24281, 24429]
```

2026-11-19 10,795 → 2026-12-18 24,429（+13,634）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a690ac9f2e7d` · [字段定义](../../DATASET.md)*
