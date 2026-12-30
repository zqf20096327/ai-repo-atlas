# TranscriptFetch/youtube-tiktok-instagram-transcript-mcp

⭐ 19 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/TranscriptFetch/youtube-tiktok-instagram-transcript-mcp) · [官网](https://transcriptfetch.com/?utm_source=github&utm_medium=mcp&utm_campaign=youtube-tiktok-instagram-transcript-mcp) · 组织维护

**给 Claude/Cursor 等 MCP 客户端提供视频转录的 MCP 服务器**

一个 Model Context Protocol 服务器，向 Claude、Cursor 等 MCP 客户端暴露 7 个工具：按 URL 获取 YouTube/TikTok/Instagram 视频字幕或时间戳转录，无字幕时调用 AI 语音转录，另含视频/频道/播放列表搜索与列出、额度查询。本地经 stdio 运行，也可接入官方托管服务器（OAuth 或 API key），按成功结果计费，失败不收费。需 Node 18+ 与 transcriptfetch.com 的 API key。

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

- 7 个 MCP 工具：转录、视频/频道/播放列表搜索与列出、额度查询
- 无字幕视频自动 AI 语音转录，失败结果不扣费
- 支持本地 stdio 与远程托管端点两种接入方式
- 转录可输出 markdown、约 500 token 分块（供向量库）等格式

## 适用场景

- 让 AI 助手直接读取并总结 YouTube/TikTok/Instagram 视频内容
- 为 RAG 流程批量抓取视频转录并按分块入库
- 在对话中搜索并整理频道或播放列表的视频清单

## 场景标签

`语音识别` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: A Model Context Protocol (MCP) server that gives Claude, Cursor and any other MCP client the transcript of a YouTube
> L42: TRANSCRIPTFETCH_API_KEY=tf_live_... npx -y transcriptfetch-mcp
> L131: docker build -t transcriptfetch-mcp .

## 星数曲线

```mermaid
xychart-beta
    title "TranscriptFetch/youtube-tiktok-instagram-transcript-mcp 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 10 --> 20
    line [11, 12, 13, 14, 15, 17, 18, 19, 19]
```

2026-12-13 11 → 2026-12-30 19（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6f850d574005` · [字段定义](../../DATASET.md)*
