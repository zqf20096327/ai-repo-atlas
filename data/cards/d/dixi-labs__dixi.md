# dixi-labs/dixi

⭐ 47 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/dixi-labs/dixi) · [官网](https://usedixi.com) · 个人维护

**给企业团队用的自托管 BI：AI 生成 HTML 报表并按行控权分享**

自托管的报表发布层：通过任一 MCP 客户端（如 Claude、ChatGPT）或手工构建 HTML 报表，报表由 spec.json、SQL 与 HTML 文本构成，可入 git。核心机制包括语义层与指标认证（计算不一致会被标记）、行级安全（服务端在发送前移除越权行）、发布前新旧数字并排对比的草稿审核、定时查询与邮件/Slack/Teams/Telegram 告警。单容器单 Node.js 进程，状态存文件，无集群。个人独立维护，AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 报表即文本：spec.json、SQL 与 HTML，可版本化与恢复
- 行级安全在服务端执行，一份链接每人只看自己的行
- 发布前草稿与线上数字并排对比，认证指标差异会被标记
- 支持 BigQuery、Snowflake、PostgreSQL、ClickHouse 等多种数据源与 dbt 导入

## 适用场景

- 让 AI 帮我把数据库查询变成可分享的 HTML 报表
- 不同部门经理打开同一链接只看到各自权限的数据
- 定时生成报表并邮件/Slack 推送，无需每个读者装客户端

## 场景标签

`数据分析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Open-source, self-hosted BI. Build reports with AI or by hand.
> L42: - **Row-level security.** One table says who sees which rows, for every report and model that uses it. Add people a
> L79: - **One container, no database to run.** One Node.js process that keeps its state in files. That also sets

## 星数曲线

```mermaid
xychart-beta
    title "dixi-labs/dixi 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 51
    line [4, 19, 32, 47, 47]
```

2026-12-27 4 → 2027-01-02 47（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a3d05f9cc34d` · [字段定义](../../DATASET.md)*
