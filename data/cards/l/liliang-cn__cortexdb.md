# liliang-cn/cortexdb

⭐ 562 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/liliang-cn/cortexdb) · [官网](https://liliang-cn.github.io/cortexdb/) · 个人维护 · 中文 README

**给编码 agent 共享本地记忆库：知识图谱+SQLite 单文件**

本地优先的 AI agent 记忆库，以单个 SQLite 文件存储，提供知识图谱、本体约束与可追溯的推理记录。通过 setup 命令接入 Claude Code、Codex、Grok Build 等编码 agent，并导入其已有笔记；多台机器可经 cortexdb-grpc 服务共享同一记忆，服务不可达时本地排队、恢复后按序同步。检索默认按词匹配、无需模型，可选内置纯 Go 嵌入模型做向量+关键词融合。提供 MCP 工具、CLI 命令与 Web 实时视图，附 LongMemEval 检索评测基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 共享单一记忆：所有机器指向一个 cortexdb-grpc 服务，离线时本地队列缓存写入
- MCP 工具默认收敛为 20 个日常工具以降低 token 占用，可按需扩展
- 默认词检索无需模型或 API key，可选进程内纯 Go 嵌入模型做分数融合
- 知识图谱支持 SPARQL、Cypher、本体、推理与历史查询

## 适用场景

- 让多个编码 agent（Claude Code/Codex 等）跨会话、跨机器共享偏好与项目事实
- 记忆关联的 git 文件变更时提示记忆过期
- 多 agent 工作流保留 DAG 节点与调用记录以供审计

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: Memory your coding agents share. Tell Claude Code something once, and Codex, your other machines and next week's ses
> L74: - **One brain, many agents — even offline.** Point every agent and machine at one `cortexdb-grpc` server. If the se
> L75: - **Small tool footprint.** `cortexdb serve` lists 20 everyday MCP tools instead of ~180 (~45k tokens); `find_tools

## 星数曲线

```mermaid
xychart-beta
    title "liliang-cn/cortexdb 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 536 --> 564
    line [538, 539, 541, 545, 547, 548, 549, 550, 551, 552, 553, 555, 557, 561, 562, 562]
```

2026-12-03 538 → 2027-01-01 562（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e4103d67fdc3` · [字段定义](../../DATASET.md)*
