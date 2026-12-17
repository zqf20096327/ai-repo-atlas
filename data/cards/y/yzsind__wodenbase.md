# yzsind/wodenbase

⭐ 461 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/yzsind/wodenbase) · 个人维护 · 中文 README

**给 AI Agent 与 HTAP 场景使用的 MySQL 兼容 Rust 数据库**

用 Rust 编写的通用数据库，定位为 HTAP（混合事务/分析处理）与 AI Agent 场景，兼容 MySQL 语法与协议，并提供 sequences、RETURNING、部分索引等 PostgreSQL 风格特性。AI 相关能力包括原生向量与属性图存储检索、RRF 混合检索、SQL 模型调用，以及可选的 REST SQL API 和 MCP Server 接口。提供 macOS/Linux/Windows 预编译包、Docker 镜像与源码构建（需 Rust 工具链、C/C++、Perl），支持 systemd/Windows 服务部署。README 含 sysbench、TPC-C/TPC-H/TPC-DS 与向量检索基准数据及测试说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生向量与属性图存储检索，RRF 混合检索与 SQL 模型调用
- MySQL 语法与协议兼容，支持 JDBC 驱动与 ROW/FULL binlog
- 可选 REST SQL API 与 MCP Server（schema 检查、SQL 执行、会话管理）
- 预编译包、Docker 镜像与源码构建三种安装方式

## 适用场景

- 用 MySQL 客户端和 JDBC 接入的 HTAP 业务数据存储
- 为 AI Agent 提供向量/图检索与业务数据的一体化访问
- 通过 MCP Server 让 Agent 发现表结构并执行 SQL
- 需要事务与分析查询跑在同一份数据上的场景

## 场景标签

`向量数据库` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L17: wodenbase is a general-purpose database built in Rust for **HTAP (hybrid
> L28: |**Built for AI agents**|Native vectors and property graph storage and retrieval, RRF hybrid retrieval, SQL model c

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/wodenbase 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 258 --> 435
    line [272, 274, 276, 405, 421]
```

2026-12-10 272 → 2026-12-17 421（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8b13247b607e` · [字段定义](../../DATASET.md)*
