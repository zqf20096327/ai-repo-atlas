# clipy-recorder/clipy-cli

⭐ 801 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/clipy-recorder/clipy-cli) · [官网](https://clipy.online/docs/cli) · 组织维护

**给终端与 AI agent 读取 Clipy 屏幕录像内容的官方 CLI**

Clipy（AI 屏幕录制服务）的终端客户端：列出、搜索、读取录像的转录（SRT/VTT）、AI 摘要与关键时刻，下载 MP4 或导出字幕。写命令（record/proof/session/mark/meet join/transcript --replace）需 ingest 权限的 key，读命令只读；--local 模式在本机构建录像、不上传。提供 setup 命令一键为 Claude/Codex/Cursor 等 coding agent 注册 skill 与 MCP server，并可将 YouTube/Loom/X/本地视频导入为 agent 可读的 AREC 格式（本地转录需下载语音模型，帧提取依赖 ffmpeg）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 一条命令为 coding agent 完成登录、skill 与 MCP server 配置
- context import 将 YouTube/Loom/X/本地视频转为 AREC agent 可读格式
- hybrid 语义+关键词的 memory search 覆盖录像与导入上下文
- --local 模式本机转录与构建，不上传任何内容

## 适用场景

- 在终端中检索与读取自己的屏幕录像转录和摘要
- 让 Claude Code/Cursor 等 agent 通过 MCP 搜索录像内容
- 把 YouTube 播放列表或 Loom 链接批量转为 agent 可读上下文
- 在 SSH/CI 等无浏览器环境中完成授权登录

## 场景标签

 · 领域:开发者工具/屏幕录制

## 证据(README 行号)

> L7: The Clipy command line. List, search, and read your screen
> L17: The canonical agent operating contract is
> L82: Wiring up a coding agent? One command signs you in, installs the Clipy skill, and

## 星数曲线

```mermaid
xychart-beta
    title "clipy-recorder/clipy-cli 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 879
    line [14, 26, 84, 106, 116, 476, 487, 489, 516, 549, 582, 729, 788, 801]
```

2026-12-10 14 → 2026-12-24 801（+787）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `97668046c123` · [字段定义](../../DATASET.md)*
