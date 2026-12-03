# aka-kika/the-librarian

⭐ 44 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/aka-kika/the-librarian) · 个人维护

**MCP 技能图书馆员：让 agent 按需索取技能，避免全量技能占用上下文**

本地运行的 MCP 服务器，位于 coding agent 与技能集合之间：技能以 markdown 留在磁盘上不进入 agent 上下文，agent 用自然语言描述任务，librarian 通过 Ollama 嵌入做语义检索，经 MMR 多样性选择与近期推荐衰减排序，可选接入 Apple 设备端基础模型重排。agent 只提交使用结果报告，统计工具汇总热门、从未命中与低成功率技能供人做删改决策。Python 3.12+，SQLite 存储，git clone 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Ollama 嵌入的技能语义检索（nomic-embed-text）
- MMR 多样性选择 + 近期推荐衰减 + brainstorm 随机 wildcard 抗重复推荐
- librarian_report 结果回报形成自策展闭环（find/report 均记入 append-only 日志）
- 可选 Apple Intelligence 设备端模型重排短名单（swiftc 编译可选二进制）

## 适用场景

- 技能集合过大导致 agent 上下文浪费或误触发时按需检索
- 根据使用数据清理从未命中或低成功率的技能
- 通过 MCP 让 Claude Code 等客户端接入本地技能库

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: **A skill librarian MCP server — your agents stop carrying the whole skill collection in context and start asking fo
> L31: A local-first MCP server that acts as a **librarian** between coding agents and a large skill collection. The colle
> L35: Every stage is local and free: Ollama embeddings, SQLite, and (optionally) Apple Intelligence.

## 星数曲线

```mermaid
xychart-beta
    title "aka-kika/the-librarian 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-12-03"]
    y-axis "stars" 41 --> 46
    line [42, 43, 44, 45, 44, 44]
```

2026-10-31 42 → 2026-12-03 44（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `cff3554b0e9b` · [字段定义](../../DATASET.md)*
