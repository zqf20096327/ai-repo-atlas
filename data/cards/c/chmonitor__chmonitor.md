# chmonitor/chmonitor

⭐ 307 · TypeScript · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/chmonitor/chmonitor) · [官网](https://chmonitor.dev) · 组织维护

**ClickHouse 集群运维监控仪表盘与 AI 优化建议工具**

面向 ClickHouse 的仪表盘与运维顾问：读取 system.* 表展示查询、合并、复制、存储与健康状态，并给出 AI 驱动的优化建议（projections、skip indexes、PREWHERE、物化视图），但不会代为执行 DDL。支持多主机单面板查看，内置 AI agent 与 MCP 供 Claude/Cursor 接入，附带 chm CLI 的 TUI 与 chm doctor。通过 Docker/K8s/Workers 等方式自托管，GPL-3.0 免费，商业许可仅提供发票与支持等服务，功能相同。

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

- 读取 system.* 表展示查询、合并、复制、存储与健康状态（30+ 图表）
- AI advisor 给出 projections、skip indexes、PREWHERE、物化视图建议，不代执行 DDL
- 内置 AI agent 与 MCP，可接入 Claude / Cursor
- chm CLI 提供实时 TUI 与 chm doctor 检查

## 适用场景

- 自托管监控多个 ClickHouse 集群的运行状况
- 让 AI 顾问给出索引与分区优化建议作为第二意见
- 在终端用 chm doctor 快速诊断集群健康

## 场景标签

 · 领域:数据库/运维监控

## 证据(README 行号)

> L22: **chmonitor** is a dashboard and advisor for ClickHouse. It reads `system.*`
> L42: |Get a second opinion|AI advisor: projections, skip indexes, PREWHERE, MVs|
> L43: |Ask in English|Built-in AI agent + MCP for Claude / Cursor|

## 星数曲线

```mermaid
xychart-beta
    title "chmonitor/chmonitor 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-26", "2026-12-09", "2026-12-13"]
    y-axis "stars" 303 --> 308
    line [304, 305, 306, 307, 307]
```

2026-11-14 304 → 2026-12-13 307（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `54bdc3884857` · [字段定义](../../DATASET.md)*
