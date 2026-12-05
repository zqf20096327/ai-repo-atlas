# liliang-cn/cortexdb

⭐ 538 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/liliang-cn/cortexdb) · [官网](https://liliang-cn.github.io/cortexdb/) · 个人维护 · 中文 README

**给编程 agent 共享本地记忆库：知识图谱+SQLite 单文件**

用 Go 编写的本地优先 agent 记忆库，将偏好、决策与项目事实存入单个 SQLite 文件，提供知识图谱（SPARQL/Cypher/本体/推理）、全文检索与可追溯的推理记录；多个 agent 与机器可通过一个 gRPC 服务器共享同一记忆。不依赖嵌入模型即可运行，添加模型后支持语义检索。以插件形式接入 Claude Code、Codex 等工具，同时提供 Go 库、CLI 与 Rust/Python/Node 客户端。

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

- 多 agent/多机器通过 cortexdb-grpc 服务器共享同一记忆
- 无嵌入模型可用，添加模型后支持语义搜索
- 知识图谱支持 SPARQL、Cypher、本体、推理与历史
- DAG 形式的 agent 工作流，附追加式调用记录

## 适用场景

- 让 Claude Code 与 Codex 跨会话记住项目决策
- 多台机器上的编程 agent 共享同一份记忆
- 在 shell 中检索团队此前的决定（cortexdb search）

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L47: - **One brain, many agents.** Point every agent and machine at one `cortexdb-grpc` server and they share it.
> L50: - **Agent workflows with a record.** Reasoning, execution, decision and validation nodes in a DAG, advanced under a

## 星数曲线

```mermaid
xychart-beta
    title "liliang-cn/cortexdb 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 461 --> 545
    line [475, 468, 476, 478, 479, 481, 488, 508, 514, 522, 526, 528, 529, 530, 531, 532, 533, 534, 536, 538, 538]
```

2026-11-02 475 → 2026-12-05 538（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `214603d2141e` · [字段定义](../../DATASET.md)*
