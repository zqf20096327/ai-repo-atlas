# TranscriptFetch/youtube-tiktok-instagram-transcript-mcp

⭐ 19 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/TranscriptFetch/youtube-tiktok-instagram-transcript-mcp) · [官网](https://transcriptfetch.com/?utm_source=github&utm_medium=mcp&utm_campaign=youtube-tiktok-instagram-transcript-mcp) · 组织维护

**给 MCP 客户端提供 YouTube/TikTok/Instagram 转录与检索的服务器**

一个 Model Context Protocol 服务器，通过 TranscriptFetch API 为 Claude Desktop、Cursor 等 MCP 客户端提供七个工具：获取视频转录（无字幕时自动 AI 语音转写）、搜索视频/频道/播放列表、列出频道视频与播放列表、查询积分余额。本地经 stdio 运行并需 API key，也可改用托管远程端点（OAuth/API key）。计费按成功结果收积分，新账号送 50 积分，失败结果不扣费；需 Node 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个 MCP 工具：转录、视频/频道/播放列表检索、积分查询
- 无字幕视频的 AI 语音转写兜底（ai_fallback 可直达音频）
- 转录支持 markdown、约 500 token 分块、时间戳开关等输出选项
- 支持本地 stdio、托管远程端点与 Docker 三种运行方式

## 适用场景

- 为 RAG 向量库批量获取带分块的视频转录文本
- 让 AI 助手搜索并总结 YouTube 播客或教程内容
- 处理无字幕短视频的语音内容提取

## 场景标签

`RAG` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L5: A Model Context Protocol server that gives any MCP client (Claude Desktop, Cursor, and others) access to the Transcr
> L21: |`get_transcript`|Transcript for a video: YouTube, TikTok, Instagram, or a direct media URL. When a video has no ca

## 星数曲线

```mermaid
xychart-beta
    title "TranscriptFetch/youtube-tiktok-instagram-transcript-mcp 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 10 --> 20
    line [11, 12, 13, 14, 15, 17, 18, 19]
```

2026-12-13 11 → 2026-12-27 19（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7a6355627c05` · [字段定义](../../DATASET.md)*
