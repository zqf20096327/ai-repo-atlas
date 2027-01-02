# meltforce/FreeReps

⭐ 42 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/meltforce/FreeReps) · [官网](https://freereps.meltforce.org/) · 个人维护

**自托管健康数据服务器：汇集多源数据并供 LLM 查询**

自托管服务器，从 Apple Health（经配套 iOS 应用）、Oura、Withings、Hevy、openGym、Alpha Progression 收集健康与训练数据，持久化存储于 PostgreSQL+TimescaleDB，并提供 Web 仪表盘查看每日概览、睡眠、营养、训练与任意指标间的相关性散点图。通过 mcp-go 将数据以 MCP 服务器形式暴露给 LLM 客户端（如 Claude Desktop）进行解读。设计上隐私优先、数据不出自托管服务器，以 Go 单二进制加 Docker Compose 部署，另提供 iOS 应用同步 HealthKit 数据。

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

- 以 MCP 服务器（stdio + Streamable HTTP）形式向 LLM 暴露健康数据
- 相关性浏览器支持任意两指标对比，含 Pearson r 与四阶滞后的 r
- iOS 应用同步 61 种 HealthKit 类型，仅发送增量数据
- Tailscale (tsnet) 默认提供零配置 TLS 与身份认证

## 适用场景

- 自托管汇总 Apple Health、Oura、Withings 等多源健康数据
- 在仪表盘中自由探索指标之间的相关性
- 通过 MCP 让 Claude 等客户端查询和解读自己的健康数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: as an MCP server for LLMs.
> L86: Other apps compute scores but are closed-source, subscription-based, and opaque. FreeReps takes the opposite approa
> L107: - **Data over scores** — Raw data + visualization + LLM instead of proprietary algorithms.

## 星数曲线

```mermaid
xychart-beta
    title "meltforce/FreeReps 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 29 --> 43
    line [30, 31, 32, 34, 35, 36, 39, 40, 42, 42]
```

2026-12-04 30 → 2027-01-02 42（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `417e6843ac5b` · [字段定义](../../DATASET.md)*
