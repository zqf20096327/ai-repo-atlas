# Filippo-Venturini/ctxvault

⭐ 74 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Filippo-Venturini/ctxvault) · [官网](https://filippo-venturini.github.io/ctxvault/) · 个人维护

**给 AI agent 的本地记忆库：分型存储、隔离与回溯查询**

CtxVault 是面向 AI agent 的本地记忆层，以 Python 库形式提供，同时附带 CLI、HTTP API 与 MCP server 四种接口。记忆按语义、程序性、情景三类 vault 组织，每类是独立索引的磁盘目录，支持按 agent 配置访问边界；情景型事实采用双时间线（生效时间与习得时间），可回溯任意过去时刻的记忆状态。数据全部留在本地，无云端服务与遥测；浏览器端提供只读记忆查看器，`--export` 可导出为单个 HTML 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义/技能/情景三类分型 vault，独立索引与结构化隔离
- 双时间线情景事实，可用时间游标回放任意过去时刻
- CLI、HTTP API、MCP server、Python client 四种接入方式
- 本地优先：vault 为普通磁盘目录，附只读本地 UI

## 适用场景

- 为多 agent 系统按角色划分私有/共享知识库并控制访问
- 让 agent 跨会话记住上下文并按语义检索
- 审计 agent 在过去某时刻知道什么并更正记忆
- 把对话经本地模型提炼为情景事实存档

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L23: CtxVault is a local memory layer for AI agents: a Python library with a CLI, an HTTP API and an MCP server. Everyth
> L25: Memory is organized into **vaults**: self-contained, directory-backed units with explicit types, one for each kind 
> L120: CtxVault exposes the same vault layer through four interfaces. Use whichever fits your context, or combine them fr

## 星数曲线

```mermaid
xychart-beta
    title "Filippo-Venturini/ctxvault 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 70 --> 75
    line [71, 72, 73, 74, 74]
```

2026-12-03 71 → 2027-01-01 74（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a9f727682ce1` · [字段定义](../../DATASET.md)*
