# HFZL4444/agy-bili

⭐ 120 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/HFZL4444/agy-bili) · [官网](https://glama.ai/mcp/servers/HFZL4444/agy-bili) · 个人维护 · 中文 README

**给 AI 编码代理读取 B 站视频内容的 MCP 服务器与插件**

面向 Google Antigravity、Claude Code、Codex 等 MCP 客户端的 Bilibili 只读读取插件：通过持久化 QR 登录与 cookie 自动轮换保持会话，提供官方 AI 摘要、光标分页字幕、评论雷达、多 P 课程解析、弹幕、关键词搜索与历史/稍后看/收藏读取；按需调用 FFmpeg 生成关键帧拼图、音频与切片，可选本地 ASR 转录。直连 B 站端点并剥离代理环境变量以规避海外 IP 限流，本地 SQLite FTS5 索引已查看内容，凭据仅存本地，限制为只读、面向个人学习研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个 MCP 工具覆盖字幕/评论/弹幕/媒体/搜索/历史读取
- QR 登录一次并自动轮换 cookie，凭据仅存本地
- FFmpeg 按需生成幻灯片/高能拼图、音频与切片，可选 faster-whisper 本地转录
- SQLite FTS5 本地知识库支持中英检索与跨视频对比

## 适用场景

- 让 Claude Code / Codex 等代理总结指定 B 站视频或课程合集
- 把教程视频导出为带时间戳字幕与幻灯片的 Obsidian/Anki 学习笔记
- 代理检索视频评论区获取勘误与避坑反馈
- 海外代理网络环境下规避 -352/-412 限流读取 B 站内容

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **100% Read-Only, Transcript-First Bilibili Reader Plugin & MCP Server for Google Antigravity, Claude Code, and Code
> L20: `agy-bili` solves all three with a **Transcript First, On-Demand Vision** architecture inspired by `dsh-bilibili`, 
> L53: - **Zero-Friction Auto-Bootstrap & 100% Read-Only**: Ships an auto-bootstrapping MCP launcher (`scripts/run_mcp.py`

## 星数曲线

```mermaid
xychart-beta
    title "HFZL4444/agy-bili 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 129
    line [21, 91, 106, 120]
```

2026-12-28 21 → 2027-01-01 120（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8c89c1cc916a` · [字段定义](../../DATASET.md)*
