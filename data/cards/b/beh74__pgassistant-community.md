# beh74/pgassistant-community

⭐ 60 · JavaScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/beh74/pgassistant-community) · [官网](https://beh74.github.io/pgassistant-blog/) · 个人维护

**面向开发者与 DBA 的 PostgreSQL 持续优化平台**

pgAssistant 是一个开源 PostgreSQL 改进平台，将数据库内省、负载分析、确定性 advisor（全局/索引/参数/Autovacuum/Fillfactor）、执行计划整理、历史快照与效果测量整合到单一 Web 界面，输出带优先级与归属的整改计划与 PDF 报告。支持单库深入分析与上千库舰队两种模式，可配合 Collector 与 Grafana 伴侣项目集中管理。AI 辅助为可选项，核心 advisor 不依赖 LLM。提供 Docker 镜像运行，非实时监控系统。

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

- 确定性 advisor 覆盖索引、参数、autovacuum、fillfactor 与 schema 检查
- Executive Plan 将发现整理为带优先级与 DEV/OPS 归属的工作包
- Workload Insights 对比多次采集，跟踪建议与负载变化
- 可选 LLM 辅助：SQL 重写、schema 反馈与上下文解释

## 适用场景

- 分析慢查询并生成索引与参数调优建议
- 管理成百上千个 PostgreSQL 实例的舰队级优先级排序
- 跟踪整改建议从提出到验证的生命周期
- 生成面向 DEV/OPS 的 PDF 整改报告

## 场景标签

 · 领域:数据库/开发运维工具

## 证据(README 行号)

> L25: pgAssistant is an open-source platform that turns PostgreSQL evidence into prioritized action. It combines database
> L34: AI assistance is optional. The core advisors remain deterministic and can be used without an LLM.
> L99: - **Optional LLM assistance** — request SQL rewrites, schema-design feedback, naming checks, and contextual explana

## 星数曲线

```mermaid
xychart-beta
    title "beh74/pgassistant-community 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 56 --> 61
    line [57, 58, 60, 60]
```

2026-11-20 57 → 2026-12-19 60（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4256793d292c` · [字段定义](../../DATASET.md)*
