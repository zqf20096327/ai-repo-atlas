# chmonitor/chmonitor

⭐ 311 · TypeScript · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/chmonitor/chmonitor) · [官网](https://chmonitor.dev) · 组织维护

**给 ClickHouse 集群提供实时监控与 AI 优化建议的仪表盘**

面向 ClickHouse 运维的仪表盘与顾问工具：读取 system.* 表展示查询、合并、复制、存储与健康状态，并给出优化建议。AI 部分包括内置 AI agent（回答 schema、存储、查询、健康问题）与 MCP 接口供 Claude/Cursor 接入，建议覆盖 projections、skip indexes、PREWHERE、物化视图。不代为执行 DDL，建议仅为建议。支持多主机、只读 SQL 控制台与 chm CLI（TUI 与 doctor 命令）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 system.* 表展示集群查询、合并、复制、存储与健康状态
- 内置 AI agent 给出索引/分区/物化视图类优化建议，不代执行 DDL
- 提供 MCP 接口供 Claude/Cursor 等 MCP 客户端使用
- 自带 chm CLI（TUI 与 chm doctor）及只读 SQL 控制台

## 适用场景

- 集中查看多个 ClickHouse 集群的查询、副本与存储状况
- 让 AI 顾问给出索引与分区方面的第二意见
- 在终端用 chm doctor 做集群诊断

## 场景标签

 · 领域:数据库监控/可观测性

## 证据(README 行号)

> L22: **chmonitor** is a dashboard and advisor for ClickHouse. It reads `system.*`
> L42: |Get a second opinion|AI advisor: projections, skip indexes, PREWHERE, MVs|
> L43: |Ask in English|Built-in AI agent + MCP for Claude / Cursor|

## 星数曲线

```mermaid
xychart-beta
    title "chmonitor/chmonitor 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 305 --> 312
    line [306, 307, 308, 309, 310, 311, 311]
```

2026-12-03 306 → 2027-01-02 311（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `274c6f4c4e57` · [字段定义](../../DATASET.md)*
