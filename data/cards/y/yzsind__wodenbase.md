# yzsind/wodenbase

⭐ 544 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/yzsind/wodenbase) · 个人维护 · 中文 README

**面向 HTAP 与 AI Agent 的 MySQL 兼容 Rust 数据库**

用 Rust 编写的通用数据库，兼容 MySQL 语法与协议，并引入 PostgreSQL 风格特性（序列、RETURNING、部分索引）。面向 HTAP 混合负载与 AI Agent 场景，内置向量与属性图存储检索、RRF 混合检索、SQL 调用外部模型、REST/MCP 接口。发行版覆盖 macOS/Linux/Windows 的预编译包与 Docker 镜像，支持 systemd 与 Windows 服务安装，运行无需 Rust 工具链；也可从源码构建（需 Rust 1.95.0、C/C++、Perl 与 MySQL 客户端）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生向量与属性图存储检索，支持 RRF 混合检索
- MySQL 语法与协议兼容，可复用 MySQL 客户端与 JDBC 驱动
- 提供 REST SQL API 与 MCP Server（库表发现、SQL 执行、会话管理）
- HTAP 单数据集事务与分析并行执行，自动 Zone Maps 索引

## 适用场景

- 为 AI Agent 提供业务数据、向量与图谱的统一存储检索
- 在 MySQL 兼容前提下承接混合事务与分析负载
- 通过 MCP Server 让 Agent 执行 SQL 与探索 schema

## 场景标签

`向量数据库` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L29: |**Built for AI agents**|Native vectors and property graph storage and retrieval, RRF hybrid retrieval, SQL model c
> L302: ## Built for AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/wodenbase 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 245 --> 571
    line [272, 274, 276, 405, 421, 461, 494, 495, 497, 521, 533, 544]
```

2026-12-10 272 → 2026-12-24 544（+272）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1845990128a3` · [字段定义](../../DATASET.md)*
