# Kaelio/ktx

⭐ 1,668 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Kaelio/ktx) · [官网](https://docs.kaelio.com/ktx) · 组织维护

**为数据与分析 agent 提供仓库上下文的本地工具**

ktx 通过源连接器、上下文构建、校验与对账，将数据库、BI 工具、建模代码与文档摄取为 wiki Markdown 和语义层 YAML，再经 CLI 与 MCP 接口向 agent 提供全文与语义搜索，把已批准的指标编译为只读 SQL 在仓库上执行。需自备 LLM API key 或本地 agent 登录（Claude Pro/Max 或 Codex 认证），本地运行、无托管服务、连接只读。npm 全局安装，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄取数据库/BI/dbt/Looker/Notion 等来源，生成 wiki Markdown 与语义层 YAML
- 通过 MCP 与 CLI 向 agent 暴露搜索，编译已批准指标为只读 SQL
- 自动检测可连接列并解析 chasm/fan trap，跨来源标记矛盾
- 本地运行，不向托管服务发送 schema 或查询结果

## 适用场景

- 让 Claude Code/Codex 等 agent 按已批准指标定义查询数仓
- 整合散落在 dbt、Looker、Metabase、Notion 与团队 wiki 的业务知识
- 复用规范 SQL，避免 agent 每次重新编写查询

## 场景标签

`数据分析` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L20: **ktx** is a self-improving context layer that teaches agents how to query your
> L35:  Serving: an agent queries ktx through MCP, which searches the wiki and semantic layer, returns approved metrics, a
> L57: - **Serves agents at execution.** Exposes CLI and MCP tools with combined

## 星数曲线

```mermaid
xychart-beta
    title "Kaelio/ktx 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1644 --> 1671
    line [1646, 1647, 1648, 1651, 1652, 1653, 1654, 1656, 1657, 1659, 1660, 1661, 1663, 1662, 1665, 1666, 1669, 1668, 1668]
```

2026-12-03 1,646 → 2027-01-01 1,668（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `95fba28a3d63` · [字段定义](../../DATASET.md)*
