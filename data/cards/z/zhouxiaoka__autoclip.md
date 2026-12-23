# zhouxiaoka/autoclip

⭐ 24,847 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://autoclip.tv/) · 个人维护 · 中文 README

**给内容创作者：本地一键把长视频剪成可发布的短视频**

开源桌面视频剪辑工具，输入视频链接、本地文件或直播回放，自动定位片段、跟踪说话人、裁切 9:16 画幅、烧录字幕，并生成封面、标题与发布文案，导出适配 TikTok/Shorts/Reels/抖音/小红书/B站等平台，含发布日历排期。本地优先设计，剪切的渲染在本地完成；LLM 可自带 API key 或用 Ollama/LM Studio 加 Whisper/SenseVoice 离线运行。另提供 CLI、MCP server 供 AI agent 调用，及 Docker/Web 部署方式。桌面安装包 macOS 签名公证，Windows 当前未签名。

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

- 本地优先：剪切与渲染在本地完成，支持 Ollama/LM Studio + Whisper/SenseVoice 离线运行
- 内置 MCP server，AI 编码 agent 可通过 uvx autoclip-mcp 直接调用剪辑功能
- 100+ 字幕样式库与 Style Cloner 参考，支持 .autoclip-style.zip 样式包导入导出
- 支持 OBS 连接与直播回放导入，21 种界面语言

## 适用场景

- 把播客、访谈、课程长视频批量剪成短视频并生成字幕封面
- 直播赛后从回放或 OBS 录制中提取高光切片
- 让 Claude Code 等 AI agent 在终端里代为执行剪辑任务
- 跨平台分发：一次剪辑适配抖音、小红书、TikTok、Shorts

## 场景标签

 · 领域:内容创作/视频工具

## 证据(README 行号)

> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 
> L26: Drop in a link, local video, or **live stream replay** — AutoClip finds the best moments, tracks the speaker, burns
> L28: **Local-first by design:** cutting and rendering run directly on your computer with no upload queues and no monthly

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiaoka/autoclip 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 12225 --> 25994
    line [13372, 14431, 16120, 16895, 17562, 18080, 18602, 19594, 20686, 21461, 22062, 22331, 22622, 23075, 23621, 23785, 23864, 23982, 24101, 24215, 24281, 24429, 24501, 24582, 24690, 24776, 24847]
```

2026-11-24 13,372 → 2026-12-23 24,847（+11,475）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e2cef7908c44` · [字段定义](../../DATASET.md)*
