# guimatheus92/mcp-video-analyzer

⭐ 161 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/guimatheus92/mcp-video-analyzer) · [官网](https://glama.ai/mcp/servers/guimatheus92/mcp-video-analyzer) · 个人维护

**给 AI agent 用的 MCP 视频分析服务器：转录+关键帧+OCR**

以 MCP server 形式运行的视频分析工具，支持 YouTube、Instagram、TikTok、Loom、X、Vimeo、直链与本地文件，输出转录文本、关键帧、OCR 文本、时间线与元数据。提供 8 个 MCP 工具（analyze_video、get_transcript、get_frames 等），无 MCP 客户端时可退化为 CLI 单次命令输出 JSON。转录优先用原生字幕，缺失时回退 Whisper；帧提取依赖捆绑的 ffmpeg-static。平台 URL 需要 yt-dlp，缺失时给出安装提示并降级。结果内存缓存 10 分钟，支持 MCP_WRITE_SIDECARS 持久化以便批量任务断点续跑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 MCP 工具：全量分析、批量、转录、元数据、关键帧、时间段深挖、单帧、连帧
- 无 MCP 客户端时自动退化为 CLI，stdout 输出单个 JSON 文档
- 原生字幕优先、Whisper 回退的转录路径，支持每调用覆盖模型与语言
- 场景切换检测抽帧并可稠密采样，支持 MCP_WRITE_SIDECARS 持久化续跑

## 适用场景

- 让 Claude Code/Cursor 等 agent 直接分析视频链接并回答内容问题
- 批量转录与抽帧本地视频文件供知识库或 RAG 处理
- 提取屏幕录制中的 UI 文字、报错信息与代码（OCR）
- 定位视频特定时间段并逐帧查看变化

## 场景标签

`RAG` `语音识别` `OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5:  Turn any video — YouTube, Instagram, TikTok, Loom, X, Vimeo, direct links, local files — into transcripts, key fram
> L14: No existing video MCP combines **transcripts + visual frames + metadata** in one tool. This one does — across Loom,
> L28: There are three ways in: the **`/video` plugin** (Claude Code — slash command + MCP server auto-configured), a plai

## 星数曲线

```mermaid
xychart-beta
    title "guimatheus92/mcp-video-analyzer 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 134 --> 163
    line [136, 137, 138, 139, 140, 143, 144, 145, 146, 150, 151, 152, 153, 155, 156, 157, 159, 161, 161]
```

2026-12-02 136 → 2026-12-31 161（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `55b5c22bf344` · [字段定义](../../DATASET.md)*
