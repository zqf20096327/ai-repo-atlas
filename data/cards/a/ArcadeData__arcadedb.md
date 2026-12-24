# ArcadeData/arcadedb

⭐ 1,317 · Java · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ArcadeData/arcadedb) · [官网](https://arcadedb.com) · 组织维护

**面向开发者的多模型 DBMS：一库支持图/文档/向量/时序**

由 OrientDB 创始人创建的多模型数据库，采用低层 Java 编写，支持 ACID 事务，单一引擎提供图、文档、键值、搜索引擎、时序、向量嵌入与地理空间等数据模型，兼容 Cypher、Gremlin、SQL、MongoDB、Redis 及 Postgres Wire 协议等多种访问方式。可用作 JVM 内嵌库（含 Python 绑定）、远程服务或容器部署，提供 full/minimal/headless/base 四种发行包及自定义打包脚本。内置 MCP Server 供 AI 助手接入，Studio 中含 AI 助手（Beta）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 DBMS 支持 7 种数据模型（图/文档/键值/搜索/时序/向量/地理空间）
- 兼容 Cypher、Gremlin、MongoDB、Redis、Postgres Wire 等多协议
- 内置 MCP Server，提供 Claude Code 插件一键安装
- 支持 Docker/Kubernetes 部署、嵌入式使用与 GraalVM native-image 构建

## 适用场景

- 构建推荐引擎：图遍历+向量相似度+时序信号组合查询
- 搭建知识图谱并配合全文检索实现 Graph RAG
- 从 Java/Python 应用内嵌使用或以 Docker 服务部署数据库

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L75: ArcadeDB is a Multi-Model DBMS created by Luca Garulli, the same founder
> L112: - **MCP Server** — Built-in Model Context Protocol server for AI assistant and LLM
> L130: - By AI assistants via the built-in MCP Server (Model Context Protocol). For

## 星数曲线

```mermaid
xychart-beta
    title "ArcadeData/arcadedb 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1258 --> 1322
    line [1263, 1264, 1265, 1266, 1267, 1269, 1271, 1275, 1276, 1279, 1280, 1287, 1290, 1293, 1296, 1297, 1302, 1309, 1311, 1312, 1314, 1313, 1316, 1317]
```

2026-11-25 1,263 → 2026-12-24 1,317（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `b60a2b8d14ec` · [字段定义](../../DATASET.md)*
