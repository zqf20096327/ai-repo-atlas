# Avierovich/openpitch

⭐ 15 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Avierovich/openpitch) · [官网](https://avierovich.github.io/openpitch/) · 个人维护

**给 AI agent 读取的开源 AI 初创公司实时情报数据库**

开源的 AI 初创公司情报数据集与 MCP 服务器：每日管道从播客、新闻、SEC EDGAR、网络抓取数据，经转写、抽取、冲突调和与来源置信度打分后以 git 提交发布，每个数字附带来源、置信度分数与版本历史。数据为只读提交内容，无服务器需运行；用户通过 MCP server 在 Claude Code/Codex 等 agent 中查询，另有静态 dashboard、JSONL 事件流与 A2A agent card。README 明示数据是概率性公开来源情报，非投资建议，覆盖广度有限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 服务器读取已提交数据，无需 API key、无需注册，uvx 零安装运行
- 每个数字带来源链接、置信度评分与随时间衰减机制
- 多源冲突时输出共识区间加矛盾标记，git 历史即审计日志
- 发布类型化事件供其他 agent 订阅（新闻稿、融资提醒等）

## 适用场景

- 让编码 agent 查询某 AI 初创公司的估值/ARR 并获得带来源的回答
- 为 newsletter 或融资监控 agent 订阅置信度过滤后的事件流
- 在查看付费尽调报告前先做免费、新鲜的公开来源初查

## 场景标签

 · 领域:风险投资/AI 初创公司情报

## 证据(README 行号)

> L5: **The open, real-time intelligence layer for AI startups — that any agent can build on.**
> L65: **No API key. No signup. No cost.** The data is already built and committed; the MCP server just reads it, and *you
> L157: **Global AI startups** — **140+ profiled** across 12 sectors (including Chinese AI labs and European names Western

## 星数曲线

```mermaid
xychart-beta
    title "Avierovich/openpitch 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1bf852f9ba7e` · [字段定义](../../DATASET.md)*
