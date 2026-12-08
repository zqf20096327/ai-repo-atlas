# strelov1/freehire

⭐ 3,880 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/strelov1/freehire) · [官网](https://freehire.me) · 个人维护

**求职者的开源职位搜索引擎：直接从公司官网聚合职位**

从公司 ATS（Workday、Greenhouse、Lever 等 184 个平台）直接抓取职位的聚合搜索引擎，聚合 8.2M+ 在招职位、100 万+公司、486 个源适配器，统一 schema 并按稳定键去重。提供分面搜索（地区、工作形式、资历、技能、薪资）、公开无密钥 HTTP API、CLI、Telegram 摘要与 MCP server。基于 Go + Fiber、PostgreSQL/pgvector、Meilisearch、langchaingo 构建，Docker Compose 一键启动整栈；爬取/富化/索引由独立的 cron 式 worker 完成。Pro 订阅提供 CV 定制、AI 助手与自动投递。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 486 个源适配器直接抓取公司 ATS 职位，统一 schema 去重
- 分面全文搜索覆盖地区/工作模式/资历/技能/薪资
- 公开无密钥 HTTP API、CLI、MCP server 与浏览器扩展
- Go worker 架构：爬取、富化、索引、通知均为独立 cron 式任务

## 适用场景

- 按地区、工作形式与资历筛选直投公司官网的职位
- 自托管整套职位聚合与搜索服务
- 通过 API 或 MCP 让 agent 检索职位数据

## 场景标签

 · 领域:招聘/求职工具

## 证据(README 行号)

> L40: - **Straight from the source.** Every listing is crawled directly from a company's
> L65: for good: every posting and every filter, AI search, alerts by email, Telegram and
> L91: |**Apply**|CV builder with ATS-safe PDF templates, deterministic CV↔vacancy scoring, AI fit analysis, CV tailoring 

## 星数曲线

```mermaid
xychart-beta
    title "strelov1/freehire 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3398 --> 3923
    line [3441, 3468, 3488, 3505, 3515, 3524, 3536, 3556, 3566, 3579, 3590, 3610, 3620, 3636, 3663, 3726, 3759, 3775, 3788, 3794, 3808, 3832, 3864, 3858, 3874, 3880, 3880]
```

2026-11-08 3,441 → 2026-12-08 3,880（+439）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `93c3d1df3406` · [字段定义](../../DATASET.md)*
