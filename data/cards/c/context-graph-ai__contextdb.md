# context-graph-ai/contextdb

⭐ 29 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/context-graph-ai/contextdb) · [官网](https://contextdb.tech) · 个人维护

**为 agent 记忆系统提供的嵌入式数据库：关系/图/向量统一事务**

Rust 编写的嵌入式数据库，将关系存储、图遍历与向量相似检索置于统一 MVCC 事务下，单文件、单进程运行。定位为 agent 记忆系统的存储层，替代 SQLite + 向量库 + 应用层图遍历的组合。通过 STATE MACHINE、DAG、IMMUNABLE、PROPAGATE 等约束由引擎强制执行策略；实例可经 iroh 在局域网或经可选 relay 双向同步，支持离线优先与按表声明冲突策略。当前提供 Rust 库与 CLI，Python/TypeScript 绑定在路线图上；仅支持精确向量检索，聚簇索引用前处于关闭状态。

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

- 关系、图（SQL/PGQ 风格 GRAPH_TABLE MATCH）与向量（<=>）在单一事务内原子更新
- STATE MACHINE/DAG/IMMUTABLE/PROPAGATE 策略约束由数据库引擎强制
- 实例间按加密身份双向同步，LAN 内经 iroh 直连，无需服务器或端口转发
- 单文件持久化（redb）+ DatabasePlugin 插件系统 + 提交订阅

## 适用场景

- 为 agent 系统存储状态、记忆与嵌入向量
- 需要数据库层强制状态机/无环依赖的业务建模
- 多设备/多节点离线优先的知识同步
- 在单进程内做图遍历与向量相似检索的混合查询

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L10: An embedded database for agentic memory systems. Relational storage, graph traversal, and vector similarity search 
> L12: If you're building agent memory today, you're probably stitching together SQLite for state, a vector database for e

## 星数曲线

```mermaid
xychart-beta
    title "context-graph-ai/contextdb 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-18", "2026-12-24"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-11-25 26 → 2026-12-24 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `53d688582793` · [字段定义](../../DATASET.md)*
