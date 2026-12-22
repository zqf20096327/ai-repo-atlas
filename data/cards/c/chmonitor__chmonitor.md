# chmonitor/chmonitor

⭐ 310 · TypeScript · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/chmonitor/chmonitor) · [官网](https://chmonitor.dev) · 组织维护

**ClickHouse 集群监控仪表盘与运维建议工具**

面向 ClickHouse 的仪表盘与顾问工具：读取 system.* 表展示查询、合并、复制、存储与健康状态，给出索引、分区、物化视图等变更建议但不代为执行 DDL。支持从单一仪表盘管理多个 ClickHouse 主机，内置只读 SQL 控制台与 `chm` CLI（TUI 与 doctor 检查）。AI 部分包括 projections/skip indexes/PREWHERE/MVs 建议、内置 AI agent，以及供 Claude/Cursor 等 MCP 客户端接入。以 Docker/Kubernetes/Workers/裸机方式运行，GPL-3.0 自托管免费，另提供商业许可。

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

- 读取 system.* 表的 30+ 图表监控（查询、合并、复制、存储）
- AI advisor：projections、skip indexes、PREWHERE、物化视图建议
- 内置 AI agent 与 MCP 接入 Claude / Cursor
- 只读 SQL 控制台与 `chm` CLI（TUI、doctor）

## 适用场景

- 实时查看 ClickHouse 集群查询、副本与存储健康状况
- 获取索引/分区/物化视图的优化建议作为第二意见
- 一个仪表盘管理多个 ClickHouse 主机
- 通过 MCP 在 Claude/Cursor 中询问集群状态

## 场景标签

 · 领域:数据库/可观测性

## 证据(README 行号)

> L22: **chmonitor** is a dashboard and advisor for ClickHouse. It reads `system.*`
> L42: |Get a second opinion|AI advisor: projections, skip indexes, PREWHERE, MVs|
> L43: |Ask in English|Built-in AI agent + MCP for Claude / Cursor|

## 星数曲线

```mermaid
xychart-beta
    title "chmonitor/chmonitor 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-09", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 304 --> 311
    line [305, 306, 307, 308, 309, 310, 310]
```

2026-11-23 305 → 2026-12-22 310（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d1c63e58d239` · [字段定义](../../DATASET.md)*
