# A79-ai/ampup-memory

⭐ 67 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/A79-ai/ampup-memory) · [官网](https://www.ampup.ai/) · 组织维护

**从成功运行中学习的 AI agent 记忆服务：给下次运行递建议**

面向编码 agent 的记忆系统：从过去的运行结果中提炼建议（advice），任务开始时通过 get_advice 提供对应技能，结束时按结果回授记忆；笔记、文档与对话被抽取为带来源引用与读取权限的 facts。存储为自有 bucket 中的 Apache Iceberg 表或本机 --local 模式。以 Rust 编写，提供服务器与 CLI、Claude Code 插件、MCP server、Python/TypeScript SDK 及 Web UI（Studio）。无模型后端时仍可存储与搜索，但 get_advice 不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从有奖励结果的过往运行中学习建议并在任务开始时提供
- 每条 fact 引用来源并强制来源级读取权限
- 存储为自有 Iceberg 表或本机 ~/.ampup-memory，--local 模式仅监听 127.0.0.1
- 提供 MCP server、Claude Code 插件、Python/TypeScript 客户端与 Studio Web UI

## 适用场景

- 让编码 agent 不再重复读文件、重复犯同样的错
- 团队把踩坑经验沉淀为可被 agent 自动调用的建议
- 在自有 bucket 中保存可审计、带权限的 agent 记忆

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: Your coding agent re-reads the same files and repeats the same mistakes, session after session. AmpUp Memory
> L54: - **Advice learned from outcomes.** Before each task, the agent asks for advice and gets one skill for that kind of
> L220: claude mcp add --transport http ampup-memory http://localhost:8080/mcp

## 星数曲线

```mermaid
xychart-beta
    title "A79-ai/ampup-memory 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 66
    line [4, 8, 13, 28, 30, 38, 44, 48, 52, 53, 61]
```

2026-11-26 4 → 2026-12-18 61（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `52906dbd8e1c` · [字段定义](../../DATASET.md)*
