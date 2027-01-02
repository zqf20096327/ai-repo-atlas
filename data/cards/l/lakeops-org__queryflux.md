# lakeops-org/queryflux

⭐ 173 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/lakeops-org/queryflux) · [官网](https://queryflux.dev/) · 组织维护

**Rust 写的多引擎 SQL 代理路由器：为工具与 AI agent 提供统一查询入口**

以 Rust 实现的 SQL 代理与路由器，在客户端与多种查询引擎（Trino、DuckDB、StarRocks、Athena、ClickHouse、ADDBC 仓库）之间提供单一接入点。支持 Trino HTTP、PostgreSQL/MySQL wire、Snowflake HTTP、Arrow Flight SQL、MCP 等前端协议；提供基于协议、header、SQL 正则、Python 脚本的路由，sqlglot 方言翻译（31+ 方言）、容量队列与配额、guardrails、OIDC/LDAP 与 OPA/Cerbos 访问控制、Prometheus 指标与 Studio Web 管理界面。需 Rust 稳定版与 Python 3.10+（sqlglot），Docker Compose/Helm 部署可选。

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

- 多协议前端：Trino HTTP、PostgreSQL/MySQL wire、Snowflake HTTP + SQL API v2、Arrow Flight SQL、MCP
- 多策略路由：协议/header/正则/客户端标签/Python/复合规则，含 fallback 组
- sqlglot 方言翻译（31+ 方言）与翻译缓存
- 代理层排队、容量租约、guardrails 与 OPA/Cerbos 访问控制，附 Studio UI 与 Prometheus/Grafana

## 适用场景

- 让 BI 工具与 AI agent 用一个端点访问多种查询引擎
- 按 header/SQL 正则等规则把查询路由到不同引擎
- 在代理层对查询做限流排队与只读、行数上限等 guardrails
- 统一不同方言 SQL 的翻译与查询审计追踪

## 场景标签

 · 领域:数据基础设施/查询网关

## 证据(README 行号)

> L5: Open-source SQL proxy and router in Rust — one endpoint for tools and AI agents across Trino, DuckDB, StarRocks, Ath
> L30: - **Speak what clients already speak** — Trino HTTP, PostgreSQL wire, MySQL wire, Snowflake HTTP + SQL API v2, Arro
> L48: |**Frontends**|Trino HTTP `:8080` · PostgreSQL wire `:5432` · MySQL wire `:3306` · Snowflake HTTP + SQL API v2 · Ar


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `76e7ae07119c` · [字段定义](../../DATASET.md)*
