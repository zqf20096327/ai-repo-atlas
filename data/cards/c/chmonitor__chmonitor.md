# chmonitor/chmonitor

⭐ 306 · TypeScript · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/chmonitor/chmonitor) · [官网](https://chmonitor.dev) · 组织维护

**面向 ClickHouse 运维者的监控仪表盘与 AI 建议顾问**

读取 ClickHouse `system.*` 表，展示集群的查询、合并、复制、存储与健康状态（30+ 图表），并给出 projections、跳数索引、PREWHERE、物化视图等优化建议；建议不自动执行 DDL。内置 AI agent 可用英文问答，并通过 MCP 接入 Claude / Cursor 等客户端；附带 `chm` CLI（TUI 与 doctor 检查）。以 Docker 镜像分发，支持 Docker/Kubernetes/Cloudflare Workers 等部署，GPL-3.0 自托管，另有付费商业许可（发票与支持服务，功能相同）。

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

- 读取 system.* 表的多主机集群监控（?host=0）
- AI advisor 输出索引/分区/物化视图建议，不自动执行 DDL
- 内置 AI agent + MCP 接入 Claude / Cursor
- `chm` CLI 提供终端 TUI 与 `chm doctor`

## 适用场景

- 集中查看多个 ClickHouse 主机的查询、复制与存储状态
- 让 AI 给出索引与物化视图优化建议作为第二意见
- 在终端用 chm doctor 快速做集群健康检查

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
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-26", "2026-12-05"]
    y-axis "stars" 302 --> 307
    line [305, 303, 304, 305, 306, 306]
```

2026-11-02 305 → 2026-12-05 306（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6e4dd2fcaae1` · [字段定义](../../DATASET.md)*
