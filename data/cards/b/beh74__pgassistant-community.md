# beh74/pgassistant-community

⭐ 57 · JavaScript · NOASSERTION · 推送 2026-11-08 · [GitHub](https://github.com/beh74/pgassistant-community) · [官网](https://beh74.github.io/pgassistant-blog/) · 个人维护

**面向开发者与 DBA 的 PostgreSQL 持续优化与诊断平台**

开源的 PostgreSQL 持续改进平台：通过数据库内省、workload 分析（pg_stat_statements）、EXPLAIN 计划解读和多个确定性 advisor（全局/索引/参数/Autovacuum/Fillfactor）生成按优先级排序的整改计划（Executive Plan），支持历史快照对比与 PDF 报告，可单库使用也可配合 Collector 与 Grafana 管理数千库的机群。LLM 辅助（SQL 重写、schema 反馈等）为可选项，核心功能不依赖 LLM。安装以 Docker 镜像为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Global/Index/Parameter/Autovacuum/Fillfactor 等确定性 advisor 生成可复现建议
- Executive Plan 将发现项整理为带优先级、责任人、依赖的工作包并输出 PDF 报告
- Collector 采集历史快照，对比连续采集的 workload 与环境变化
- 可选 LLM 辅助：SQL 重写、schema 设计反馈、命名检查与解释

## 适用场景

- 排查慢查询并获取索引与参数调优建议
- 跟踪整改建议的执行状态与 workload 改善效果
- 集中管理数百上千个 PostgreSQL 数据库的优先级与趋势

## 场景标签

 · 领域:数据库/运维工具

## 证据(README 行号)

> L25: pgAssistant is an open-source platform that turns PostgreSQL evidence into prioritized action. It combines database
> L34: AI assistance is optional. The core advisors remain deterministic and can be used without an LLM.
> L99: - **Optional LLM assistance** — request SQL rewrites, schema-design feedback, naming checks, and contextual explana

## 星数曲线

```mermaid
xychart-beta
    title "beh74/pgassistant-community 星数(近 2 点)"
    x-axis ["2026-10-29", "2026-12-01"]
    y-axis "stars" 56 --> 58
    line [57, 57]
```

2026-10-29 57 → 2026-12-01 57（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `74fa86035b58` · [字段定义](../../DATASET.md)*
