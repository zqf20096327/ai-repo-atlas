# liliang-cn/cortexdb

⭐ 552 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/liliang-cn/cortexdb) · [官网](https://liliang-cn.github.io/cortexdb/) · 个人维护 · 中文 README

**给编码 Agent 的共享本地记忆库：知识图谱+单文件存储**

以 Go 编写的本地优先 Agent 记忆库，全部数据存于一个 SQLite 文件。以插件形式接入 Claude Code、Codex、Cursor 等编码 Agent，自动捕获会话中的偏好、决策与项目事实，在下次会话开始前召回；多台机器可通过一个 gRPC 服务器共享同一记忆。内置知识图谱（SPARQL/Cypher/本体/推理）、DAG 形式的 Agent 工作流记录，无需嵌入模型即可运行，可选接入嵌入模型获得语义搜索。同时提供 CLI、MCP 服务器、gRPC 服务器及 Rust/Python/Node 客户端。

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

- 单 SQLite 文件存储，local-first 架构
- 通过插件机制接入 Claude Code/Codex/Cursor 等多款编码 Agent，并经 gRPC 服务器实现多机共享
- 知识图谱支持 SPARQL/Cypher/本体/推理
- 无嵌入模型也可运行，可选添加模型用于语义搜索

## 适用场景

- 让多个编码 Agent 和多台机器共享同一份项目记忆
- 在会话间保留偏好、决策与项目事实
- 为 Agent 工作流提供可追溯的执行与决策记录

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: Memory your coding agents share. Tell Claude Code something once, and Codex, your other machines and next week's ses
> L59: - **One brain, many agents.** Point every agent and machine at one `cortexdb-grpc` server and they share it.
> L63: - **A real knowledge graph.** SPARQL, Cypher, ontology, inference and history, if you want to go deeper.

## 星数曲线

```mermaid
xychart-beta
    title "liliang-cn/cortexdb 星数(近 17 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 528 --> 554
    line [530, 531, 532, 533, 534, 536, 538, 539, 541, 545, 547, 548, 549, 550, 551, 552, 552]
```

2026-11-23 530 → 2026-12-22 552（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c030d77c4d6a` · [字段定义](../../DATASET.md)*
