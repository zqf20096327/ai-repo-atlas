# umutkeltek/healthsave-observatory

⭐ 118 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/umutkeltek/healthsave-observatory) · [官网](https://healthsave.app/for/self-hosters/?utm_source=github-observatory) · 个人维护

**自托管健康数据观测台：本地存储分析 Apple Health 等可穿戴数据**

自托管的个人健康数据聚合与分析服务器：通过 HealthSave iPhone/Android 应用、可穿戴插件及 Garmin/Samsung 文件导入，将多设备数据写入自有机上的 TimescaleDB 单一记录，各设备数据保持独立不混合。基于普通统计计算趋势、离群值、信号关联与恢复评分，无需 AI 模型。提供 Web 仪表盘、REST API、Grafana 仪表盘、MQTT/Home Assistant 集成，以及可选的本地 LLM（Ollama）周报摘要。默认拒绝出站流量，无云服务依赖。免费运行，另含可选付费备份服务与 App 内一次性购买的 Pro 功能。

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

- 多来源健康数据汇入 TimescaleDB 单一记录，各设备数据保持分离
- 基于自身历史而非人群平均计算发现，含数据与计算过程展示
- 提供 REST API、CSV/JSON 导出、Grafana 与 Home Assistant/MQTT 集成
- MCP 连接器可将 Claude Code/Desktop 只读接入个人健康记录

## 适用场景

- 把 Apple Watch 健康数据同步到自建服务器并脱离云端管理
- 在 Home Assistant 或 Grafana 中使用个人健康信号
- 将验血报告、基因数据与健康记录在本地关联分析
- 用本地 LLM 对已计算的健康发现生成周报摘要

## 场景标签

 · 领域:个人健康数据管理/自托管服务

## 证据(README 行号)

> L5:  HealthSave Observatory receives Apple Health data from the HealthSave iPhone app and stores it in PostgreSQL on you
> L153:  How it works: the HealthSave iPhone app and other wearables and files send data to the API on your server. The AP
> L155: The API stores every reading with the device it came from. The worker computes findings with plain statistics: tre
> L149: - **A weekly brief, if you want one.** A local model (Ollama) can summarize findings that were already computed. A

## 星数曲线

```mermaid
xychart-beta
    title "umutkeltek/healthsave-observatory 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-27"]
    y-axis "stars" 106 --> 119
    line [107, 108, 109, 111, 112, 111, 112, 113, 114, 115, 116, 117, 118]
```

2026-11-28 107 → 2026-12-27 118（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3e4a74ac09f2` · [字段定义](../../DATASET.md)*
