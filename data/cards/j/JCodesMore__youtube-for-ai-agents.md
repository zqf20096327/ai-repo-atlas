# JCodesMore/youtube-for-ai-agents

⭐ 80 · TypeScript · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/JCodesMore/youtube-for-ai-agents) · [官网](https://dsc.gg/jcodesmore) · 个人维护

**让 AI agent 搜索、观看、剪辑 YouTube 视频的 MCP 工具服务器**

以 MCP 服务器形式提供 11 个 YouTube 工具：搜索视频/频道/播放列表、读取带时间戳的字幕、获取画面帧与评论、下载 MP4/M4A、按时间戳剪切片段并拼接成集锦。无需 API key 与账号，可选 Google 登录以缓解限流并解锁年龄限制视频。下载与剪辑依赖 yt-dlp 和 ffmpeg，首次使用时自动获取官方构建。支持 Claude Code 插件安装，也可接入任意 MCP 客户端，需 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个 YouTube 工具：搜索、字幕、帧、评论、下载、剪辑、集锦拼接
- 无需 API key 与账号，可选登录缓解限流
- 提供 doctor 自检命令与代理、默认语言等配置项
- Claude Code 内附带 youtube skill 与并行观看视频的 video-watcher agent

## 适用场景

- 让 coding agent 搜索并总结 YouTube 视频要点
- 从两小时播客中提取带时间戳的重点
- 把多个视频的片段剪成一个集锦
- 读取视频画面中的代码或评论内容

## 场景标签

 · 领域:AI Agent 工具/媒体处理

## 证据(README 行号)

> L84: The tools are an MCP server, so any MCP client can use them. Full guides: Codex · Cursor · OpenCode · Gemini CLI · 
> L64: |`youtube_search`|Find videos, channels or playlists, with date, length and sort filters|

## 星数曲线

```mermaid
xychart-beta
    title "JCodesMore/youtube-for-ai-agents 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 56 --> 82
    line [58, 64, 65, 67, 68, 69, 71, 73, 75, 77, 78, 79, 80]
```

2026-11-07 58 → 2026-12-07 80（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0a99efa2cdb2` · [字段定义](../../DATASET.md)*
