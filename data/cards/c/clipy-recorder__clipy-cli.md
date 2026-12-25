# clipy-recorder/clipy-cli

⭐ 847 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/clipy-recorder/clipy-cli) · [官网](https://clipy.online/docs/cli) · 组织维护

**Clipy 屏幕录制器的终端客户端：读取/搜索录制转录与摘要**

Clipy（自称 AI-native 屏幕录制器，覆盖 Mac/Windows/Chrome/iOS/Android 与网页端）的官方命令行客户端。终端内列出、搜索、读取录制的转录（SRT/VTT）、AI 摘要与关键片段，下载 MP4、导出字幕；提供 headless 录制（record）、会话标记、Chrome 扩展诊断读取等功能。可通过 setup claude/codex/cursor 一条命令为编码 agent 注册 skill 与 MCP server；context import 可将 YouTube/Loom/X/本地视频转成 agent 可读的 AREC 捆绑包，本地转录需下载语音模型。读命令只读，写命令需 ingest 权限 key；--local 模式不上传任何数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- list/search/transcript/summary 命令读取录制的转录、摘要与关键片段
- clipy setup <agent> 一条命令注册 skill 与 MCP server（claude/codex/cursor/windsurf/opencode）
- context import 将 YouTube/Loom/X/本地视频转为 agent 可读的 AREC 格式捆绑包
- --local 模式在本机完成转录与帧提取，不上传数据

## 适用场景

- 在终端或 CI 中读取和搜索录制内容的转录与摘要
- 让 Claude Code/Cursor 等编码 agent 通过 MCP 搜索录制记忆
- 把 YouTube/Loom/本地视频导入为 agent 可读的上下文材料
- 无账号地在本地转录视频并导出字幕

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: Clipy is the AI-native screen recorder, with apps for
> L16: people and their AI tools can both act on what was recorded. This package is its terminal client.
> L42: recording as text an AI agent reads. `clipy summary <id>` prints the TL;DR, key points

## 星数曲线

```mermaid
xychart-beta
    title "clipy-recorder/clipy-cli 星数(近 15 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 930
    line [14, 26, 84, 106, 116, 476, 487, 489, 516, 549, 582, 729, 788, 801, 847]
```

2026-12-10 14 → 2026-12-25 847（+833）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `405ece577df4` · [字段定义](../../DATASET.md)*
