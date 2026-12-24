# meltforce/FreeReps

⭐ 35 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/meltforce/FreeReps) · [官网](https://freereps.meltforce.org/) · 个人维护

**自托管健康数据服务器：聚合指标并提供 MCP 接口供 LLM 查询**

自托管服务器，从 Apple Health、Oura、Withings、Hevy 等来源采集健康与训练数据，写入 PostgreSQL+TimescaleDB 持久存储，通过 Web 仪表盘提供指标时序、睡眠、运动、相关性散点图等可视化，并以 MCP server 形式供 LLM 客户端访问。查询时按来源优先级去重重叠测量。Go 单二进制 + Docker Compose 部署，默认经 Tailscale 鉴权，隐私数据不出本地服务器，可关闭的遥测为零。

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

- 以 MCP server（mcp-go，stdio + Streamable HTTP）向 LLM 暴露健康数据
- 任意指标对任意指标的相关性浏览器：散点图 + Pearson r 及四个滞后的 r
- 查询时按可配置来源优先级去重（如 Oura 与 Apple Watch 重叠指标）
- Go 单二进制内嵌 Web UI，Docker Compose 部署，Tailscale 零配置 TLS

## 适用场景

- 把 Apple Health/Oura 等数据汇总到自己可查询的数据库
- 在 Claude Desktop 等客户端中通过 MCP 查询自己的健康数据
- 探索不同健康指标之间的相关性
- 用原始数据和 LLM 解读替代封闭的评分算法应用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: as an MCP server for LLMs.
> L104: - **Data over scores** — Raw data + visualization + LLM instead of proprietary algorithms.
> L117: |MCP|mcp-go, stdio + Streamable HTTP|

## 星数曲线

```mermaid
xychart-beta
    title "meltforce/FreeReps 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 23 --> 36
    line [24, 25, 27, 28, 30, 31, 32, 34, 35, 35]
```

2026-11-25 24 → 2026-12-24 35（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5abfd59f75a8` · [字段定义](../../DATASET.md)*
