# meltforce/FreeReps

⭐ 39 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/meltforce/FreeReps) · [官网](https://freereps.meltforce.org/) · 个人维护

**自托管健康数据服务器：聚合多源数据并以 MCP 供 LLM 使用**

自托管服务器，从 Apple Health、Oura、Withings、Hevy、openGym、Alpha Progression 收集健康与训练数据，持久化到 PostgreSQL + TimescaleDB，通过 Web 仪表盘提供任意指标相关性分析、睡眠、训练、趋势可视化，并将数据暴露为 MCP 服务器供 LLM 调用。Go 单二进制 + 内嵌前端，Docker Compose 部署，默认通过 Tailscale 提供认证与 TLS；配套 iOS 应用同步 HealthKit 数据，数据保留在用户自己的服务器上。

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

- 将健康数据暴露为 MCP 服务器（stdio + Streamable HTTP），供 Claude Desktop 等 LLM 客户端调用
- 相关性浏览器：任意两指标散点图叠加 Pearson r 及四阶滞后重算
- 多数据源查询时去重，按可配置的来源优先级合并
- Tailscale (tsnet) 零配置 TLS 与身份认证，无遥测外发

## 适用场景

- 把 Apple Watch、Oura 等设备数据汇总到自己控制的服务器上
- 用 LLM 通过 MCP 查询和解读自己的健康数据
- 探索不同健康指标之间的相关性
- 家庭实验室 (homelab) 中自托管健康数据仪表盘

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: it through a web dashboard with freely configurable correlations, and exposes it
> L8: as an MCP server for LLMs.
> L104: - **Data over scores** — Raw data + visualization + LLM instead of proprietary algorithms.

## 星数曲线

```mermaid
xychart-beta
    title "meltforce/FreeReps 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 26 --> 40
    line [27, 28, 30, 31, 32, 34, 35, 36, 39, 39]
```

2026-11-28 27 → 2026-12-27 39（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d30af65b8575` · [字段定义](../../DATASET.md)*
