# chmonitor/chmonitor

⭐ 310 · TypeScript · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/chmonitor/chmonitor) · [官网](https://chmonitor.dev) · 组织维护

**给 ClickHouse 集群做实时监控并给出 AI 运维建议的面板**

面向 ClickHouse 的仪表盘与运维顾问：读取 system.* 表展示查询、合并、复制、存储与健康状态，并提供建议性输出（projections、skip indexes、PREWHERE、物化视图），不代为执行 DDL。内置 AI agent 与 MCP 接口供 Claude/Cursor 等客户端提问，另带 chm CLI（TUI 与 doctor 检查）。支持多主机、Docker/K8s/Workers 部署，GPL-3.0 自托管，商业许可仅提供发票与支持等权益，功能与免费版相同。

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

- 读取 system.* 表，30+ 图表展示集群状态
- AI advisor 给出 projections/索引/PREWHERE/MV 建议，不自动执行 DDL
- 内置 AI agent + MCP，可接入 Claude / Cursor
- chm CLI 提供终端 TUI 与 chm doctor 检查

## 适用场景

- 日常监控 ClickHouse 集群的查询、复制与存储健康
- 让 AI 给索引与分区优化建议后人工执行
- 从一个面板管理多个 ClickHouse 主机

## 场景标签

`数据分析` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f02c9ecec70d` · [字段定义](../../DATASET.md)*
