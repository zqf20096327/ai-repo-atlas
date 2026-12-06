# neo4j-labs/meta-knowledge-graph

⭐ 39 · Python · 推送 2026-11-07 · [GitHub](https://github.com/neo4j-labs/meta-knowledge-graph) · 组织维护

**AI agent 的图结构记忆层：用 Neo4j 持久化会话经验**

基于 Neo4j 的 agent 记忆层，由两个组件构成闭环：生命周期钩子脚本记录每次会话事件、在提交提示词时注入项目上下文，并在 Stop 时运行 LLM 记忆抽取生成 :Learning 与 :Observation 条目；MCP 服务器将项目记忆、底层图谱与持久化系统提示词以工具形式提供给 agent。通过插件支持 Claude Code 与 Codex，其他 MCP-capable harness 可挂接相同的钩子脚本。宿主前提为 uv 与可访问的 Neo4j 实例；记忆按 user id 区分，系统提示词本身冻结不重写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生命周期钩子捕获会话，LLM 抽取循环生成 :Learning 与 :Observation 时间线条目
- MCP 服务器以工具形式提供项目记忆、图谱查询与 Cypher 读取
- 按 user id 隔离记忆，每个用户拥有独立 UserProfile 节点
- 提供 Claude Code 与 Codex 插件安装路径及 B2B 销售 agent 端到端示例

## 适用场景

- 让编码 agent 跨会话记住项目决策与经验教训
- 多用户环境下按用户隔离地回忆 agent 记忆
- 用 Neo4j 图谱查询 agent 的历史工作记录

## 场景标签

`Agent 记忆` `知识图谱` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: The **Meta Knowledge Graph** (MKG) is a self-improving, graph-structured memory
> L15: - **MCP server (`meta-knowledge-graph`)** — surfaces project memory, the underlying
> L59: **MCP server** (Neo4j / BigQuery / neocarta tools) — and the only host

## 星数曲线

```mermaid
xychart-beta
    title "neo4j-labs/meta-knowledge-graph 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-20", "2026-11-27", "2026-12-06"]
    y-axis "stars" 32 --> 40
    line [33, 36, 37, 38, 39, 39]
```

2026-11-06 33 → 2026-12-06 39（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `425a85096faf` · [字段定义](../../DATASET.md)*
