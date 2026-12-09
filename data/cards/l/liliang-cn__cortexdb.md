# liliang-cn/cortexdb

⭐ 539 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/liliang-cn/cortexdb) · [官网](https://liliang-cn.github.io/cortexdb/) · 个人维护 · 中文 README

**为编码 agent 提供跨会话共享的本地优先记忆库，含知识图谱**

以单个 SQLite 文件存储的本地优先 AI agent 记忆库：将用户偏好、决策与项目事实在协作过程中捕获，并在下次提示前召回。核心机制包括知识图谱（SPARQL/Cypher/本体/推理/历史）、DAG 形式的 agent 工作流记录（推理/执行/决策/校验节点，append-only 调用记录）。通过插件接入 Claude Code、Codex、Cursor 等编码工具，多 agent 与多机器可指向同一个 gRPC 服务器共享记忆；无需嵌入模型即可运行，添加模型后支持语义搜索。提供 Go 库、CLI 与多语言客户端。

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

- 单个 SQLite 文件存储，本地优先
- 多 agent 与多机器通过 gRPC 服务器共享同一记忆
- 知识图谱支持 SPARQL、Cypher、本体与推理
- 无需嵌入模型即可运行，可选模型启用语义搜索

## 适用场景

- 让 Claude Code 与 Codex 跨会话、跨机器共享项目偏好与决策
- 为 agent 工作流保留可追溯的推理与调用记录
- 不依赖云服务在本地管理 agent 长期记忆

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L36: Cursor loads the same plugin from `.cursor-plugin/plugin.json`. Its hooks inject project memory at session start, a
> L49: - **One brain, many agents.** Point every agent and machine at one `cortexdb-grpc` server and they share it.
> L52: - **Agent workflows with a record.** Reasoning, execution, decision and validation nodes in a DAG, advanced under a

## 星数曲线

```mermaid
xychart-beta
    title "liliang-cn/cortexdb 星数(近 19 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09"]
    y-axis "stars" 472 --> 545
    line [478, 479, 481, 488, 508, 514, 522, 526, 528, 529, 530, 531, 532, 533, 534, 536, 538, 539, 539]
```

2026-11-10 478 → 2026-12-09 539（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3e175e88294c` · [字段定义](../../DATASET.md)*
