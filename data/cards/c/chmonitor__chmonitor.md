# chmonitor/chmonitor

⭐ 310 · TypeScript · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/chmonitor/chmonitor) · [官网](https://chmonitor.dev) · 个人维护

**给 ClickHouse 运维者的监控仪表盘与 AI 优化建议工具**

面向 ClickHouse 集群的仪表盘与运维顾问：读取 system.* 表展示查询、合并、复制、存储与健康状态，提供 30+ 图表、拓扑视图、只读 SQL 控制台及 chm CLI（TUI 与 chm doctor）。AI 部分包括给出 projections、跳数索引、PREWHERE、物化视图建议的 AI advisor，以及内置 AI agent 和 MCP 接入 Claude/Cursor 等客户端。明确不自动执行 DDL，建议仅为建议。以 Docker/K8s/裸机/Workers 部署，GPL-3.0 可自托管，另有付费商业许可（购买支持与发票，功能相同）。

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

- 读取 system.* 表展示集群查询、合并、复制、存储、健康状态
- AI advisor 给出 projections、skip indexes、PREWHERE、物化视图建议
- 内置 AI agent 并提供 MCP 接入 Claude / Cursor
- chm CLI 提供终端 TUI 与 chm doctor 检查

## 适用场景

- 监控多个 ClickHouse 主机的查询、复制与存储状况
- 获取索引/分区/物化视图的 AI 优化建议
- 通过自然语言询问集群 schema、存储与健康状况
- 终端内用 chm doctor 做集群诊断

## 场景标签

 · 领域:数据库运维/可观测性

## 证据(README 行号)

> L22: **chmonitor** is a dashboard and advisor for ClickHouse. It reads `system.*`
> L42: |Get a second opinion|AI advisor: projections, skip indexes, PREWHERE, MVs|
> L43: |Ask in English|Built-in AI agent + MCP for Claude / Cursor|

## 星数曲线

```mermaid
xychart-beta
    title "chmonitor/chmonitor 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-09", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 304 --> 311
    line [305, 306, 307, 308, 309, 310]
```

2026-11-22 305 → 2026-12-21 310（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `eadddb78d606` · [字段定义](../../DATASET.md)*
