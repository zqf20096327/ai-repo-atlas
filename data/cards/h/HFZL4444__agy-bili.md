# HFZL4444/agy-bili

⭐ 120 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/HFZL4444/agy-bili) · [官网](https://glama.ai/mcp/servers/HFZL4444/agy-bili) · 个人维护 · 中文 README

**给 AI 编码代理读取 B 站视频的插件与 MCP 服务器**

以字幕优先架构为 Antigravity、Claude Code、Codex 等代理提供 9 个只读 MCP 工具：读取视频 AI 摘要、章节、游标分页字幕、评论中的勘误/避坑卡片，按需用 FFmpeg 生成关键帧拼图、音频与切片；本地 SQLite FTS5 索引已看字幕形成知识库，支持导出 Obsidian 笔记与 Anki CSV。需 Python 3.10+，FFmpeg 为可选依赖，凭据仅存本地，不执行写操作。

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

- 9 个固定只读 MCP 工具（登录/提取/系列/评论/弹幕/媒体/搜索/列表/诊断）
- 本地 ASR 顾问支持 faster-whisper、whisper.cpp、whisper CLI，无强制重依赖
- SQLite FTS5 本地知识库，BM25 回退与可选本地向量 RRF（fastembed/Ollama）
- QR 登录自动刷新 cookie、多账号隔离、提示注入隔离（untrusted_content）

## 适用场景

- 让 Claude Code/Codex 等代理直接读取并总结 B 站课程视频
- 40+ 小时长课中定位精确到分秒的字幕片段
- 把课程导出为带 PPT 拼图的 Obsidian 笔记和 Anki 卡片
- 海外代理环境下诊断 Bilibili -352/412 反爬限制

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L20: `agy-bili` solves all three with a **Transcript First, On-Demand Vision, Local Second-Brain** architecture — strict
> L68: Sign in once via the Antigravity **AGY Bili** sidebar QR tab, ask the agent to run `bili_login(action="start")`, or
> L74: claude mcp add agy-bili -- uvx --from agy-bili agy-bili-mcp

## 星数曲线

```mermaid
xychart-beta
    title "HFZL4444/agy-bili 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 129
    line [21, 91, 106, 120, 120]
```

2026-12-28 21 → 2027-01-02 120（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `262892af6003` · [字段定义](../../DATASET.md)*
