# meltforce/FreeReps

⭐ 42 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/meltforce/FreeReps) · [官网](https://freereps.meltforce.org/) · 个人维护

**自托管健康数据服务器：聚合健康指标并以 MCP 供 LLM 查询**

自托管服务器，从 Apple Health（经 iOS 应用）、Oura、Withings、Hevy 等来源收集健康与训练数据，存入 PostgreSQL + TimescaleDB，通过 Web 仪表盘可视化：每日概览、任意指标间相关性探索（Pearson r）、睡眠图、营养与运动分析等。以 MCP server 形式（mcp-go，stdio + Streamable HTTP）向 LLM 暴露数据。Go 单二进制 + Docker Compose 部署，默认经 Tailscale 认证。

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

- 从 Apple Health、Oura、Withings、Hevy 等多来源聚合数据并做查询时去重
- 相关性探索器：任意指标配对、散点图、Pearson r 与四个滞后点的 r
- MCP server 接口（stdio + Streamable HTTP）供 LLM 客户端访问
- Go 单二进制内嵌 Web UI，Docker Compose 部署，隐私数据留在自托管服务器

## 适用场景

- 把 Apple Health / Oura 等健康数据集中到自己的服务器并长期保存
- 在仪表盘上探索不同健康指标之间的相关性
- 让 Claude 等 LLM 客户端通过 MCP 查询和解读自己的健康数据
- 家庭实验室（homelab）环境中的私有健康数据中枢

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: it through a web dashboard with freely configurable correlations, and exposes it
> L8: as an MCP server for LLMs.
> L107: - **Data over scores** — Raw data + visualization + LLM instead of proprietary algorithms.
> L120: |MCP|mcp-go, stdio + Streamable HTTP|

## 星数曲线

```mermaid
xychart-beta
    title "meltforce/FreeReps 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 27 --> 43
    line [28, 30, 31, 32, 34, 35, 36, 39, 40, 42, 42]
```

2026-12-03 28 → 2027-01-01 42（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `372ec2d7315c` · [字段定义](../../DATASET.md)*
