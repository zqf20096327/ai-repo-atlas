# liliang-cn/cortexdb

⭐ 555 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/liliang-cn/cortexdb) · [官网](https://liliang-cn.github.io/cortexdb/) · 个人维护

**编码 agent 的本地共享记忆库：图谱+本体，单 SQLite 文件**

面向 Claude Code、Codex、Cursor 等编码 agent 的本地优先记忆层：以单个 SQLite 文件存储，提供知识图谱、本体约束与可追溯推理。记忆在工作过程中被捕获并在下一次提示前召回；多 agent 与多机器可指向同一 gRPC 服务器共享一个记忆库。内置词法搜索，无需模型；可选内置多语言向量模型实现语义搜索，无需 API key。另提供 CLI、MCP 服务器、gRPC 服务器、Web 实时视图及 Rust/Python/Node 客户端。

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

- 多 agent 共享同一记忆库（经 cortexdb-grpc 服务器）
- 词法搜索开箱即用，内置多语言模型可加语义搜索且无需 API key
- 知识图谱支持 SPARQL、Cypher、本体、推理与历史
- DAG 形式的 agent 工作流及 append-only 调用记录

## 适用场景

- 让多个编码 agent 和多台机器共享项目偏好、决策与事实
- 为 agent 工作流保留可追溯的执行与决策记录
- 本地离线环境下为 agent 提供语义记忆检索

## 场景标签

`Agent 记忆` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L5: Memory your coding agents share. Tell Claude Code something once, and Codex, your other machines and next week's ses
> L59: - **One brain, many agents.** Point every agent and machine at one `cortexdb-grpc` server and they share it.
> L62: - **Agent workflows with a record.** Reasoning, execution, decision and validation nodes in a DAG, advanced under a

## 星数曲线

```mermaid
xychart-beta
    title "liliang-cn/cortexdb 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 530 --> 557
    line [532, 533, 534, 536, 538, 539, 541, 545, 547, 548, 549, 550, 551, 552, 553, 555, 555]
```

2026-11-27 532 → 2026-12-26 555（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6e1fbb62f7ef` · [字段定义](../../DATASET.md)*
