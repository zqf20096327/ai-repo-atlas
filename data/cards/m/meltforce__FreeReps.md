# meltforce/FreeReps

⭐ 32 · Go · MIT · 推送 2026-12-12 · [GitHub](https://github.com/meltforce/FreeReps) · [官网](https://freereps.meltforce.org/) · 个人维护

**自托管健康数据服务器：聚合多源数据并以 MCP 接口供 LLM 查询**

自托管服务器，从 Apple Health、Oura、Withings、Hevy、openGym、Alpha Progression 等来源采集健康与训练数据，持久化存储后通过 Web 仪表盘可视化，支持任意指标间相关性探索（散点图、Pearson r、滞后重算）、睡眠分期、心率区间、GPS 路线等视图。服务器以 MCP 协议对外暴露数据供 LLM 客户端读取。基于 Go 单二进制 + PostgreSQL/TimescaleDB，Docker Compose 部署，通过 Tailscale 或应用登录控制访问，另提供配套 iOS 应用同步 HealthKit 数据。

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

- 作为 MCP 服务器向 LLM 暴露健康数据（stdio + Streamable HTTP）
- 相关性浏览器：任意指标对比，含 Pearson r 与滞后分析
- 查询时按来源优先级去重，避免多设备重复计数
- Go 单二进制 + 内嵌前端，Docker Compose 部署

## 适用场景

- 在自建服务器上集中存储 Apple Watch、Oura 戒指等多源健康数据
- 让 Claude Desktop 等客户端通过 MCP 查询自己的健康记录
- 分析睡眠、心率与训练指标之间的相关性
- 替代闭源订阅制健康评分应用，保留原始数据所有权

## 场景标签

`数据分析` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L8: as an MCP server for LLMs.
> L104: - **Data over scores** — Raw data + visualization + LLM instead of proprietary algorithms.
> L117: |MCP|mcp-go, stdio + Streamable HTTP|

## 星数曲线

```mermaid
xychart-beta
    title "meltforce/FreeReps 星数(近 8 点)"
    x-axis ["2026-11-14", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13"]
    y-axis "stars" 23 --> 33
    line [24, 25, 27, 28, 30, 31, 32, 32]
```

2026-11-14 24 → 2026-12-13 32（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `355662b6ca33` · [字段定义](../../DATASET.md)*
