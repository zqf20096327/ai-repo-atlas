# sjjian/openhare

⭐ 827 · Dart · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/sjjian/openhare) · [官网](https://sjjian.github.io/openhare/) · 个人维护 · 中文 README

**面向开发者与 DBA 的 AI 驱动跨平台桌面 SQL 客户端**

基于 Flutter 构建的跨平台桌面 SQL 客户端，覆盖 Windows/macOS/Linux，支持 MySQL、PostgreSQL、SQL Server、SQLite、DuckDB、ClickHouse、Oracle、MongoDB、Redis 等多数据库连接。AI 功能包括 SQL 编写/优化/理解辅助、查询结果转图表与 BI 组件；AI 运行在隔离沙箱中，并提供 SQL 查询、修改、高危语句与平台操作的细粒度权限控制。数据库驱动以 Go 实现于 pkg/db_driver/go_impl，经 Dart FFI 由 Flutter 客户端调用；采用 Apache License 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多数据库连接：MySQL/PostgreSQL/SQL Server/SQLite/DuckDB/ClickHouse/Oracle/MongoDB/Redis
- AI 辅助编写、优化与理解 SQL，查询结果生成图表与 BI 组件
- AI 隔离沙箱运行与细粒度 SQL 权限控制（allow/ask/deny）
- Flutter 原生桌面 UI，无 WebView 或内置浏览器引擎

## 适用场景

- 日常开发中跨多种数据库编写与执行 SQL
- 将查询结果转为图表做数据分析
- DBA 管理工作流中对高危语句做权限管控

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: openhare is an AI-powered, cross-platform desktop SQL client with multi-database support, built for everyday develop
> L22: - **Lightweight & Native**: Download, install, and run in seconds — no WebView or bundled browser engine. Built wit

## 星数曲线

```mermaid
xychart-beta
    title "sjjian/openhare 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-17", "2026-12-26", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 821 --> 828
    line [822, 823, 822, 823, 824, 827, 827]
```

2026-12-04 822 → 2027-01-02 827（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a553d5c18aa2` · [字段定义](../../DATASET.md)*
