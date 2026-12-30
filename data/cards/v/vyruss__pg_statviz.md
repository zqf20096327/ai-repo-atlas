# vyruss/pg_statviz

⭐ 116 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/vyruss/pg_statviz) · 个人维护

**PostgreSQL 统计的时序快照、可视化与可选 LLM 图表解读工具**

由 PostgreSQL 扩展与 Python 命令行工具组成的工具对：扩展通过 pgstatviz.snapshot() 采集 PostgreSQL 累计与动态统计的时序快照存入数据库表；工具用 pandas 和 Matplotlib 从快照生成选定时间范围的可视化，覆盖锁、等待事件、WAL、检查点、缓存命中率、复制等 17 个分析模块。可选 --ai 模式调用云端或本地 LLM（要求视觉能力模型）为每张图生成带 [HEALTHY]/[WARNING]/[CRITICAL] 判定与修复建议的 HTML 报告，prompt 中注入 pg_settings 快照与确定性规则发现，并以 severity floor 防止判定被下调。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扩展以 SQL 函数采集 PostgreSQL 统计快照，支持 cron 定时调度
- 17 个性能分析模块，pandas 重采样支持大量数据点绘图
- --ai 可选模式生成带 HEALTHY/WARNING/CRITICAL 判定与修复建议的 HTML 报告
- 确定性规则发现注入 prompt 并设 severity floor，LLM 判定不得低于规则最差结论

## 适用场景

- 持续跟踪 PostgreSQL 性能随时间的变化趋势
- 排查阻塞锁、等待事件、WAL 与检查点问题
- 调优前借助 AI 报告获取基于实际配置的图表解读

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: `pg_statviz` is a minimalist extension and utility pair for time series analysis and visualization
> L13: Optionally, an AI analysis mode can produce per-module HTML reports
> L271: `pg_statviz` can optionally generate AI-powered analysis of each chart, producing

## 星数曲线

```mermaid
xychart-beta
    title "vyruss/pg_statviz 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-30"]
    y-axis "stars" 111 --> 117
    line [112, 114, 115, 116, 116]
```

2026-12-19 112 → 2026-12-30 116（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9637ccc4cf4d` · [字段定义](../../DATASET.md)*
