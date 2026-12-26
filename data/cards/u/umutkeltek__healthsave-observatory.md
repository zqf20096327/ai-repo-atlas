# umutkeltek/healthsave-observatory

⭐ 117 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/umutkeltek/healthsave-observatory) · [官网](https://healthsave.app/for/self-hosters/?utm_source=github-observatory) · 个人维护

**自托管健康数据观测台：同步 Apple Health 到自有服务器**

自托管健康数据聚合平台：通过 iPhone/Android 配套 App、可穿戴直连插件与 Garmin/Samsung 文件导入，把多来源健康数据写入自服务器上的 TimescaleDB 单一记录，且各设备数据不混算。以本地统计（趋势、离群值、信号关联、恢复分数）计算发现，无需 AI 模型；提供 Web 仪表盘、REST API、Grafana 与 MQTT/Home Assistant 输出，默认拒绝外发数据。AI 仅作可选层：Ollama 本地模型生成每周简报，或经 MCP 以只读方式接入 Claude 客户端。基础功能免费，App 全历史自动同步需一次性购买 Pro，另有付费托管备份计划。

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

- 多来源健康数据写入 TimescaleDB，按设备分列记录
- 发现由本地统计计算得出，不依赖 AI 模型
- 可选 Ollama 本地模型生成周报，云模型仅在用户开启后接收派生结果
- 经 MCP 以只读方式接入 Claude Code / Claude Desktop

## 适用场景

- 把 Apple Health 等可穿戴数据集中到自家服务器长期保存
- 在 Home Assistant 或 Grafana 中查看健康传感器与图表
- 用自己的本地或云端 AI 查询个人健康记录

## 场景标签

 · 领域:个人健康数据管理/自托管

## 证据(README 行号)

> L5:  HealthSave Observatory receives Apple Health data from the HealthSave iPhone app and stores it in PostgreSQL on you
> L149: - **A weekly brief, if you want one.** A local model (Ollama) can summarize findings that were already computed. A
> L155: The API stores every reading with the device it came from. The worker computes findings with plain statistics: tre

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ba4aec7c81f2` · [字段定义](../../DATASET.md)*
