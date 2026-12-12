# selim163/reel-lens-mcp

⭐ 6 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/selim163/reel-lens-mcp) · [官网](https://pypi.org/project/reel-lens-mcp/) · 个人维护 · 中文 README

**本地 MCP 服务器：让 AI 助手观看并理解视频内容**

一个本地运行的 MCP 服务器，将 TikTok、Instagram Reels、YouTube、X 视频链接或本地视频文件转化为 AI 助手可消费的内容：经 yt-dlp 下载视频、按场景抽取静帧、用 faster-whisper 在本机生成带时间戳的转录，并提供创作者元数据。面向使用 Claude Desktop、Claude Code、ChatGPT 桌面版、Cursor 等 MCP 客户端的用户。无 API key，下载、抽帧与转录全部在本地完成；默认 Whisper small 模型（约 480 MB），可选 CUDA 加速。仅支持桌面端 stdio 模式，不支持移动端或浏览器。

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

- 本地 faster-whisper 转录，无 API key
- 全视频按场景静帧 + 指定时刻帧（支持 crop 放大）
- bug_report 提示词将录屏转为带时间戳的复现报告并脱敏
- 内置 bug_report / watch_video / watch_file / frames_at 四类工具， yt-dlp 支持数百站点

## 适用场景

- 让 Claude 观看应用演示视频并复现其中的应用
- 把屏幕录制转成逐步复现的 bug 报告
- 提取视频中的菜谱、摘要、翻译或事实核查
- 查看视频中指定时刻的屏幕内容

## 场景标签

`语音识别` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L30: reel-lens is a local MCP server that gives Claude what it needs to understand a video:
> L68: **AI apps:** tested in Claude Code and Claude Desktop (Windows 11). Every app that can start a local MCP server can

## 星数曲线

```mermaid
xychart-beta
    title "selim163/reel-lens-mcp 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-12 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `6bb079555a34` · [字段定义](../../DATASET.md)*
