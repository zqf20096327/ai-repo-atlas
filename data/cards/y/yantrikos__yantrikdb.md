# yantrikos/yantrikdb

⭐ 83 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/yantrikos/yantrikdb) · [官网](https://yantrikdb.com) · 个人维护

**为 AI agent 提供带遗忘与矛盾检测的认知记忆引擎**

以可嵌入 Rust 库（含 Python 绑定）形式提供的记忆管理引擎，提供时间衰减、矛盾检测、自主整合、知识图谱与 HNSW 向量召回，五个索引共用一个单文件存储。默认捆绑 potion-base-8M 嵌入模型（离线时回退到内置 64 维小模型），无外部嵌入服务依赖。配套 yantrikdb-server 提供 HTTP API、MCP server 与 openraft 多节点集群。安装走 pip / crates.io；需避免同进程内第二个 SQLite 库写入同一文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个索引：HNSW 向量、知识图谱、时间索引、衰减堆、KV 存储
- 内置嵌入模型，离线可回退到 64 维捆绑模型，无下载强制
- MCP server 支持 Claude/Cursor/Windsurf/Copilot 客户端接入
- 自带可复现评测脚本（benchmark/graph_lift/competitors）

## 适用场景

- 给 MCP 兼容的 AI agent 添加持久记忆与自动矛盾检测
- 在本地单文件场景下替代纯文件式记忆（CLAUDE.md 等）
- 用知识图谱与时间查询做实体关联和日程类回忆
- 多节点部署时用 openraft 集群保证 read-your-writes

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L8: YantrikDB is the engine that manages memories instead of just storing them —
> L22: ### For AI agents (MCP — works with Claude, Cursor, Windsurf, Copilot)
> L18: Want a server instead of a library? yantrikdb-server wraps this engine with an HTTP API, a live demo, and multi-nod

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 67 --> 84
    line [68, 72, 73, 75, 76, 77, 78, 79, 81, 82, 83, 83]
```

2026-11-06 68 → 2026-12-06 83（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ab828967791b` · [字段定义](../../DATASET.md)*
