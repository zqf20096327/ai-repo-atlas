# umutkeltek/healthsave-observatory

⭐ 117 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/umutkeltek/healthsave-observatory) · [官网](https://healthsave.app/for/self-hosters/?utm_source=github-observatory) · 个人维护

**自托管健康数据观测台：聚合可穿戴数据到自有数据库**

接收来自 HealthSave iPhone 应用、Health Auto Export、Garmin/Samsung 文件导入及早期插件的可穿戴与血液检测数据，统一存入自有服务器上的 TimescaleDB，各设备数据分开保存。提供 Web 仪表盘、REST API、Grafana 面板、MQTT/Home Assistant 传感器输出；发现项由普通统计计算（趋势、离群值、恢复分），不依赖 AI 模型；可选本地 Ollama 模型生成每周摘要。默认拒绝外发数据，Docker 部署，支持 amd64/arm64。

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

- 多源数据聚合：Apple Health、Garmin、Samsung、Whoop、23andMe 基因数据等，各设备记录分开保留
- 发现项用普通统计计算，不依赖 AI 模型
- 数据输出可控：MCP 连接 Claude、Home Assistant、Grafana、REST API、CSV/JSON 导出
- 默认拒绝外发（default-deny egress），原始读数不出自有数据库

## 适用场景

- 在自有服务器上集中管理 Apple Watch 和多品牌可穿戴的健康数据
- 把健康信号接入 Home Assistant 或 Grafana 做自动化和图表
- 用本地 LLM 对已计算的发现项生成每周摘要
- 在本地比对 23andMe 基因数据与公开 ClinVar 记录

## 场景标签

 · 领域:健康/自托管数据平台

## 证据(README 行号)

> L146: - **Your own AI.** In the Observatory folder on your server (`~/healthsave-observatory` if you followed Quick star
> L151: - **A weekly brief, if you want one.** A local model (Ollama) can summarize findings that were already computed. A
> L157: The API stores every reading with the device it came from. The worker computes findings with plain statistics: tre

## 星数曲线

```mermaid
xychart-beta
    title "umutkeltek/healthsave-observatory 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 110 --> 119
    line [111, 112, 111, 112, 113, 114, 115, 116, 117, 118, 117, 117]
```

2026-12-03 111 → 2027-01-02 117（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1ec48f9530a5` · [字段定义](../../DATASET.md)*
