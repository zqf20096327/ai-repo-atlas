# cube-js/cube

⭐ 21,759 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/cube-js/cube) · [官网](https://cube.dev) · 组织维护

**开源语义层：统一指标定义，供 BI、应用与 AI agent 调用**

Cube Core 是开源语义层：在代码中一次性定义指标、维度、连接与访问规则，通过 SQL、REST、GraphQL API 暴露给下游的 BI 工具、自定义应用或 AI agent。无头设计（不带 UI），支持 Snowflake、Databricks、BigQuery、Presto、Amazon Athena、Postgres 等 SQL 数据源，内置关系型缓存引擎提供亚秒延迟与高并发。本地或自托管经 Docker 运行；开发模式会关闭 JWT 校验，仅限本地调试，不可暴露公网。另有基于它的商业产品 Cube。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,374 位贡献者
- 涨星:近 1 天 **+8**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 2,321,961(100 个 release)

## 能力要点

- 代码化定义指标/维度/连接/访问规则，经 SQL、REST、GraphQL API 暴露
- 支持 Snowflake、Databricks、BigQuery、Presto、Athena、Postgres 等数据源
- 内置关系型缓存引擎，提供亚秒级 API 延迟与高并发
- 与商业产品 Cube 数据模型双向兼容

## 适用场景

- 为内部 BI 与嵌入式分析提供统一指标层
- 让 AI agent 通过标准 API 消费受治理的业务指标
- 自托管构建自定义分析应用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: __Cube Core is the open-source semantic layer.__ Define metrics, dimensions, joins, and access rules once in code, t
> L26: Cube Core is an open, standalone semantic layer that any analytics application or AI agent can consume through stan

## 星数曲线

```mermaid
xychart-beta
    title "cube-js/cube 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 21229 --> 21807
    line [21277, 21284, 21294, 21297, 21307, 21312, 21313, 21322, 21330, 21338, 21345, 21342, 21343, 21351, 21366, 21372, 21376, 21380, 21388, 21411, 21420, 21443, 21452, 21600, 21655, 21745, 21759]
```

2026-11-24 21,277 → 2026-12-23 21,759（+482）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `263331dea65a` · [字段定义](../../DATASET.md)*
