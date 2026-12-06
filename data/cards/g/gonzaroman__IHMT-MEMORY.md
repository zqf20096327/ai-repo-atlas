# gonzaroman/IHMT-MEMORY

⭐ 39 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/gonzaroman/IHMT-MEMORY) · [官网](https://github.com/gonzaroman/IHMT-MEMORY) · 个人维护

**给 AI 编码 agent 提供跨会话长期记忆的 MCP 服务器**

以 stdio MCP 服务器形式为 AI 编码 agent 提供长期记忆：记忆存储为本地磁盘上的纯文本/JSON 文件树，查询按树结构逐层下降（root→branch→leaf），打开文件数随深度而非总量增长。支持多 agent（Claude Code/Codex/opencode）共享同一记忆，记录变更历史并标记 OUTDATED，歧义查询返回候选而非猜测。零第三方依赖，仅需 Python 3.10+ 标准库；提供 GUI 浏览器界面（ES/EN 双语）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆为本地纯文本文件树，可复制、备份、版本控制
- 多 agent 共享同一记忆：Claude Code、Codex、opencode 互通
- 时间感知：旧记忆保留为历史并标记 OUTDATED
- 检索成本为 beam × log_B(n) 文件读取，检索量约 200–900 tokens

## 适用场景

- 让编码 agent 记住技术决策与环境配置，新会话不再重复说明
- 在多个 agent 工具间共享同一份长期记忆
- 把项目笔记/源码摄入记忆树并检索历史变更

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6: **Long-term memory for your AI coding agents.** Tell your agent something once — a decision, how
> L150: A universal, domain-agnostic long-term memory for LLMs, stored as a recursive tree of plain files on
> L215: `mcp_server.py` exposes the tree to Claude Code as nine tools in three families: long-term memory,

## 星数曲线

```mermaid
xychart-beta
    title "gonzaroman/IHMT-MEMORY 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-28", "2026-12-06"]
    y-axis "stars" 36 --> 40
    line [38, 37, 38, 39, 39]
```

2026-11-06 38 → 2026-12-06 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `65761e8b6269` · [字段定义](../../DATASET.md)*
