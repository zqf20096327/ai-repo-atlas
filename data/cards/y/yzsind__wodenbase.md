# yzsind/wodenbase

⭐ 521 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/yzsind/wodenbase) · 个人维护 · 中文 README

**面向 HTAP 与 AI agent 的 MySQL 兼容数据库**

用 Rust 编写的通用数据库，主打 HTAP（事务与分析混合负载）与 AI agent 场景：兼容 MySQL 语法、协议与 binlog，并提供 PostgreSQL 风格的序列、RETURNING、部分索引等特性。面向 agent 的机制包括原生向量与属性图存储检索、RRF 混合检索、SQL 模型调用以及 REST/MCP 接口。提供多平台预编译包、Docker 镜像与源码构建，内置 Windows/Linux 服务安装器；默认端口 8738，新建数据目录生成 root 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MySQL 协议与语法兼容，可复用 MySQL 客户端与 JDBC 驱动
- 原生向量与属性图存储检索，支持 RRF 混合检索与 SQL 模型调用
- 提供 REST SQL API 与 MCP Server（工具覆盖 schema 检查、SQL 执行、会话管理）
- 预编译包覆盖 macOS Apple Silicon/Linux x86_64/ARM64/Windows x64

## 适用场景

- 为 AI agent 提供带向量与图检索的业务数据库
- 单库同时承载事务写入与分析查询
- 用 MySQL 客户端无缝替换现有 MySQL 实例

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L17: wodenbase is a general-purpose database built in Rust for **HTAP (hybrid
> L28: |**Built for AI agents**|Native vectors and property graph storage and retrieval, RRF hybrid retrieval, SQL model c
> L301: ## Built for AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/wodenbase 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 248 --> 545
    line [272, 274, 276, 405, 421, 461, 494, 495, 497, 521]
```

2026-12-10 272 → 2026-12-22 521（+249）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d7847fa386f5` · [字段定义](../../DATASET.md)*
