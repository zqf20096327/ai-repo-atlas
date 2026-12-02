# FalkorDB/falkordb-ts

⭐ 55 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/FalkorDB/falkordb-ts) · [官网](https://www.falkordb.com/) · 组织维护

**FalkorDB 图数据库的 Node.js/TypeScript 客户端库**

falkordb-ts 提供 Node.js 环境下连接 FalkorDB 图数据库的 TypeScript 客户端。开发者可通过它执行 Cypher 查询、查询参数绑定、读取精确 bigint 整数、获取执行统计（stats），客户端内置 schema 缓存机制（SCHEMA_HASH）以解码紧凑回复，支持 TCP/URL/TLS 连接配置、图卸载（stubs）查询与集群部署。README 给出 docker 启动服务端与 npm 安装客户端两种方式，v7 版本存在破坏性变更并提供迁移指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Cypher 查询与参数绑定（含 Float32Array 向量、对象、bigint）
- SCHEMA_HASH 模式缓存机制解码紧凑回复，兼容旧版服务器
- integers:'bigint' 选项精确读取超出 Number.MAX_SAFE_INTEGER 的整数
- 支持集群部署、TLS/socket 配置与图卸载 stubs 查询

## 适用场景

- 在 Node.js/TypeScript 应用中连接并查询 FalkorDB 图数据库
- 需要精确处理大整数结果的图数据读写
- 在集群或图卸载部署环境下管理图数据访问

## 场景标签

 · 领域:数据库工具/SDK

## 证据(README 行号)

> L11: `falkordb` is a FalkorDB client for Node.js.
> L96: `graph.query`, `graph.roQuery` and the methods built on them (such as `graph.callProcedure`) send `SCHEMA_HASH` wit
> L137: `GRAPH.STUBS` is provided by the FalkorDB Enterprise graph-offloading module, so on deployments

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/falkordb-ts 星数(近 5 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-12-02"]
    y-axis "stars" 53 --> 56
    line [54, 55, 54, 55, 55]
```

2026-10-30 54 → 2026-12-02 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `aa7b2322f0c3` · [字段定义](../../DATASET.md)*
