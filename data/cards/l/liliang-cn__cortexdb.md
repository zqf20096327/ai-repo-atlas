# liliang-cn/cortexdb

⭐ 534 · Go · MIT · 推送 2026-11-29 · [GitHub](https://github.com/liliang-cn/cortexdb) · [官网](https://liliang-cn.github.io/cortexdb/) · 个人维护 · 中文 README

**给编码 agent 的本地共享记忆库：知识图谱+SQLite 单文件**

用 Go 编写的本地优先 agent 记忆库，将偏好、决策、项目事实存入单个 SQLite 文件，以知识图谱（SPARQL/Cypher、本体、推理、历史）组织，并提供 Web 视图查看每次召回与变更。面向使用 Claude Code、Codex 等 agent 的开发者，通过插件市场、MCP 工具、gRPC 服务器或 Go/shell/Rust/Python/Node 客户端接入，使多个 agent 与多台机器共享同一份记忆；可在无嵌入模型下工作，添加模型后支持语义检索。MIT 许可。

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

- 多个 agent 与多台机器经 cortexdb-grpc 服务器共享同一记忆
- 知识图谱支持 SPARQL、Cypher、本体、推理与历史查询
- 无嵌入模型亦可运行，可选模型启用语义搜索
- DAG 工作流节点带 append-only 调用记录

## 适用场景

- 让 Claude Code 记住一次、其他 agent 与后续会话也能用
- 团队/多机环境下集中管理 agent 记忆
- 用 Web 视图在桌面或手机上查看图谱与召回历史

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: Memory your coding agents share. Tell Claude Code something once, and Codex, your other machines and next week's ses
> L41: - **One brain, many agents.** Point every agent and machine at one `cortexdb-grpc` server and they share it.
> L44: - **Agent workflows with a record.** Reasoning, execution, decision and validation nodes in a DAG, advanced under a

## 星数曲线

```mermaid
xychart-beta
    title "liliang-cn/cortexdb 星数(近 22 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 462 --> 540
    line [472, 473, 474, 475, 468, 476, 478, 479, 481, 488, 508, 514, 522, 526, 528, 529, 530, 531, 532, 533, 534, 534]
```

2026-10-29 472 → 2026-12-01 534（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8a36c45ab9f8` · [字段定义](../../DATASET.md)*
