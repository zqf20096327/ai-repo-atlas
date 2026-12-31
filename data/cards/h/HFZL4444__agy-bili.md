# HFZL4444/agy-bili

⭐ 106 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/HFZL4444/agy-bili) · [官网](https://glama.ai/mcp/servers/HFZL4444/agy-bili) · 个人维护

**给 AI agent 读 B 站视频的 MCP 服务器与插件**

为 Google Antigravity、Claude Code、Codex 等 MCP 客户端提供 Bilibili 只读读取能力：扫码登录并自动轮换 cookie，提取官方 AI 摘要、光标分页字幕、评论、弹幕、动态与专栏文章；支持多 P 课程/合集的跨分 P 字幕搜索与 Obsidian 批量导出，可按需用 FFmpeg 生成幻灯片拼图、关键帧、音频与片段，可选本地 faster-whisper/whisper-cli 转录；内置 SQLite FTS5 离线知识库。需 Python 3.10+，FFmpeg 为可选依赖，仅访问公开端点、限个人学习研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化扫码登录与 cookie 自动轮换刷新
- 官方 AI 摘要、光标分页字幕、热门/最新评论雷达
- FFmpeg 按需生成拼图/关键帧/音频/片段，可选本地 ASR 转录
- SQLite FTS5 离线知识库与 Obsidian/Anki 导出

## 适用场景

- 让编码 agent 总结 B 站教程视频的字幕与评论
- 把多 P 课程批量导出为 Obsidian 笔记与 Anki 卡片
- 在海外代理环境下避免 B 站风控限流地读取内容
- 为看过的视频建立本地全文检索知识库

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: **100% Read-Only, Transcript-First Bilibili Reader Plugin & MCP Server for Google Antigravity, Claude Code, and Code
> L20: `agy-bili` solves all three with a **Transcript First, On-Demand Vision** architecture inspired by `dsh-bilibili`, 
> L84: ## Using with Any Standard MCP Client (Claude Code / Codex / Cursor / Windsurf)

## 星数曲线

```mermaid
xychart-beta
    title "HFZL4444/agy-bili 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 13 --> 114
    line [21, 91, 106]
```

2026-12-28 21 → 2026-12-31 106（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c63b672a0eda` · [字段定义](../../DATASET.md)*
