# umutkeltek/healthsave-observatory

⭐ 117 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/umutkeltek/healthsave-observatory) · [官网](https://healthsave.app/for/self-hosters/?utm_source=github-observatory) · 个人维护

**自托管健康数据观测站：聚合穿戴数据到本地数据库并提供仪表盘**

面向在自有服务器上管理个人健康数据的用户：从 HealthSave iPhone 应用、Health Connect、穿戴设备插件及 Garmin/Samsung 文件导入接收数据，写入规范的 TimescaleDB 记录；以纯统计计算趋势、离群值与信号关联，不做人群对比、不合并多设备读数。提供 Web 仪表盘、REST API、Grafana 面板与 Home Assistant MQTT 传感器，默认拒绝对外出站流量，无云端账号；核心免费，提供付费备份托管计划与可选的本地 LLM 周报。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地优先架构：数据存于自有 PostgreSQL/TimescaleDB，无云服务依赖
- 多数据源接入：Apple Health、Health Connect、Whoop/Amazfit 插件、Garmin/Samsung 文件导入、血检 CSV/PDF、基因数据
- 输出通道：Web 仪表盘、REST API、Grafana、MQTT/Home Assistant、只读 MCP 连接器
- 发现由普通统计计算生成，无需 AI 模型

## 适用场景

- 在 Home Assistant 中展示 Apple Health 传感器数据
- 用 Grafana 对个人健康指标自建 SQL 图表
- 把多来源健康数据合并为单一本地记录并导出 CSV/JSON

## 场景标签

 · 领域:个人健康数据管理/自托管服务

## 证据(README 行号)

> L5:  HealthSave Observatory receives Apple Health data from the HealthSave iPhone app and stores it in PostgreSQL on you
> L149: - **A weekly brief, if you want one.** A local model (Ollama) can summarize findings that were already computed. A
> L153:  How it works: the HealthSave iPhone app and other wearables and files send data to the API on your server. The AP

## 星数曲线

```mermaid
xychart-beta
    title "umutkeltek/healthsave-observatory 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-26"]
    y-axis "stars" 105 --> 118
    line [106, 107, 108, 109, 111, 112, 111, 112, 113, 114, 115, 116, 117, 117]
```

2026-11-27 106 → 2026-12-26 117（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a927006701dd` · [字段定义](../../DATASET.md)*
