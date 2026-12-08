# zhouxiaoka/autoclip

⭐ 23,075 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://autoclip.tv/) · 个人维护 · 中文 README

**本地运行的 AI 长视频自动切片桌面工具，产出可直接发布的短视频**

开源桌面工具（MIT，无订阅），将链接、本地视频或直播回放自动剪成短视频：选取高光片段、说话人跟踪、烧录字幕、生成封面与发布文案，输出适配 TikTok/Shorts/Reels/抖音/小红书/B站等平台。切片与渲染在本机完成；LLM 可用自带 API key 的云服务商，或经 Ollama/LM Studio + Whisper/SenseVoice 完全离线运行。提供桌面安装包（macOS Apple Silicon / Windows x64）、uvx/pip 的 CLI+MCP 服务与 Docker/Web 部署；v1.6 新增风格克隆模板、6 种直播回放源与 OBS 自动捕获。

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

- 本地优先：切片与渲染在本机执行，支持 Ollama/LM Studio + Whisper/SenseVoice 离线运行
- 内置 MCP 服务器，可由 Claude Code/Cursor 等 AI 编码代理调用剪辑
- AI 风格克隆：从参考短视频提取排版/配色/动效生成可复用 .zip 模板（36 个模板）
- 6 种直播回放源（OBS/Twitch/YouTube/Kick/Discord/本地录制）与 OBS WebSocket 自动捕获

## 适用场景

- 把播客、访谈、课程长视频批量剪成多平台短视频
- 直播结束后自动从 OBS/Twitch 回放生成高光切片
- 不想上传视频到云端、希望离线本地剪辑
- 通过终端里的 AI 代理（MCP）直接指挥视频剪辑

## 场景标签

`图像视频处理` · 领域:感知与多模态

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a3f2eb99366f` · [字段定义](../../DATASET.md)*
