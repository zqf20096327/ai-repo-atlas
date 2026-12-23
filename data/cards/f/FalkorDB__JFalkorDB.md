# FalkorDB/JFalkorDB

⭐ 23 · Java · BSD-3-Clause · 推送 2026-12-21 · [GitHub](https://github.com/FalkorDB/JFalkorDB) · [官网](https://www.falkordb.com/) · 组织维护

**FalkorDB 图数据库的官方 Java 客户端**

FalkorDB 图数据库的 Java 客户端库，通过 Maven Central 发布。提供图的查询（Cypher）、pipeline 与事务接口，支持从环境变量解析连接配置（FALKORDB_URL/SENTINEL 等），自动探测 Redis Sentinel 与 Redis Cluster 端点并跟随主从切换与槽迁移。0.17.x 起以新的 Pipeline/Transaction API 替代基于 Jedis 类型的旧接口，旧 API 在 0.18.0 移除。面向在 Java 服务中读写 FalkorDB 图数据的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Maven Central 依赖引入的 FalkorDB Java 客户端
- pipeline 与事务队列接口，可混合 Redis 命令
- 环境变量驱动的连接配置（URL/Sentinel/Host 等解析顺序）
- 自动探测并接入 Redis Sentinel 与 Redis Cluster，跟随 failover 与 MOVED/ASK 重定向

## 适用场景

- 在 Java 应用中执行 Cypher 查询读写 FalkorDB 图数据
- 构建以知识图谱为存储的 LLM 应用后端
- 在 Redis Cluster 或 Sentinel 部署上管理图数据的高可用访问

## 场景标签

 · 领域:数据库/开发工具

## 证据(README 行号)

> L12: # JFalkorDB
> L16: FalkorDB Java client
> L63: A transaction is the `MULTI`/`EXEC` of Redis (or Valkey) applied to graph commands; FalkorDB itself has no

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/JFalkorDB 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-24 23 → 2026-12-23 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `840f8513fd66` · [字段定义](../../DATASET.md)*
