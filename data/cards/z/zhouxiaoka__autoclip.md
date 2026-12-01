# zhouxiaoka/autoclip

⭐ 18,602 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://zhouxiaoka.github.io/autoclip_intro/) · 个人维护 · 中文 README

**给创作者：本地一键把长视频剪成多平台短视频**

开源（MIT）桌面 AI 视频剪辑工具，输入视频链接、本地文件或直播回放，自动找高光时刻、跟踪说话人、烧录字幕、生成封面与发布文案，输出适配抖音、小红书、TikTok、Reels、Shorts、Bilibili 的短视频。剪 cut 与渲染在本机完成，分析走云端 API 或本地 Ollama/LM Studio 加 Whisper/SenseVoice 可完全离线；提供三种形态：桌面安装包、CLI/MCP（uvx autoclip-mcp，可被 Claude Code 等编程 agent 调用）、Docker 自托管 Web UI。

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

- 本地优先剪辑渲染，MIT 许可、无订阅费用
- 提供 MCP 服务器，AI agent 可经 uvx autoclip-mcp 直接调用剪辑
- AI Style Cloner 从参考短视频提取模板并支持品牌变量
- 6 种直播回放源（OBS/Twitch/YouTube/Kick/Discord/本地）

## 适用场景

- 把播客、访谈、课程批量剪成短视频发布
- 直播结束后自动截取高光片段
- 让编程 agent 通过 MCP 在终端里完成剪辑任务
- 无 API key 离线生成带字幕的短视频

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 
> L51: **Local-first by design:** cutting and rendering run directly on your computer with no upload queues and no monthly
> L191: |**AI agents / CLI / MCP**|`uvx autoclip-mcp` or `npx skills add zhouxiaoka/autoclip`|Python 3.10+ (3.11 recommend

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiaoka/autoclip 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 8799 --> 19493
    line [9820, 9856, 9874, 9896, 9911, 9690, 10125, 10255, 10311, 10364, 10404, 10454, 10509, 10599, 10673, 10795, 11162, 12122, 12776, 13372, 14431, 16120, 16895, 17562, 18080, 18602, 18602]
```

2026-10-29 9,820 → 2026-12-01 18,602（+8,782）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `fb8304963b06` · [字段定义](../../DATASET.md)*
