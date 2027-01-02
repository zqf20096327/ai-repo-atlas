# GrafeoDB/grafeo-memory

⭐ 14 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/GrafeoDB/grafeo-memory) · [官网](http://grafeo.dev/ecosystem/grafeo-memory) · 组织维护

**给 AI agent 提供单文件长期记忆的 Python 库**

基于 GrafeoDB（内嵌图数据库，带向量检索）的 agent 记忆层，全部数据存于单个 .grafeo 文件，无需服务器或 Docker。核心是 reconciliation loop：用 LLM 从对话中抽取事实与实体关系，与已有记忆做向量+图检索比对，由 LLM 决定 ADD/UPDATE/DELETE/NONE 后写回。支持 pydantic-ai 模型字符串接入任意 provider，含本地 Ollama 路径；提供多用户分区视图、匿名会话、变更历史审计，并内置 CLI 与 MCP server。决策引擎可换成带置信度的 decision model 或 hybrid 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抽取-检索-调解-执行的 reconciliation loop 记忆写入管线
- 单文件持久化：图+向量+历史存于一个 .grafeo 文件，完全本地运行
- pydantic-ai 模型字符串接入任意 LLM provider，含 Ollama 本地模型
- decision model / hybrid 引擎可减少 LLM 调用；内置 CLI 与 MCP server

## 适用场景

- 给对话型 agent 加上跨会话的长期记忆
- 需要本地运行、数据不出设备的记忆方案
- 多用户场景下按 user_id 隔离各自记忆库
- 通过 MCP server 让支持 MCP 的客户端使用记忆功能

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: AI memory layer powered by GrafeoDB, an embedded graph database with native vector search.
> L38: grafeo-memory implements the **reconciliation loop**, the intelligence layer that decides what to remember:
> L171: ## Supported LLM Providers

## 星数曲线

```mermaid
xychart-beta
    title "GrafeoDB/grafeo-memory 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-30", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-17 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9496e902ff75` · [字段定义](../../DATASET.md)*
