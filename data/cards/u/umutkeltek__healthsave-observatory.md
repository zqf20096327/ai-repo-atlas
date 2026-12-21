# umutkeltek/healthsave-observatory

⭐ 117 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/umutkeltek/healthsave-observatory) · [官网](https://healthsave.app/for/self-hosters/?utm_source=github-observatory) · 个人维护

**自托管健康数据仪表盘：本机汇总穿戴与体检数据**

与 HealthSave iPhone 应用配套的自托管仪表盘：将 Apple Health、早期插件及 Garmin/Samsung 文件导入的数据汇入本机 TimescaleDB 单一记录，各设备数据保持独立。Worker 用普通统计计算趋势、离群值、信号关联与恢复分（无需 AI 模型）；数据按个人基线解读而非人群均值。可选本地 LLM（Ollama）生成摘要，云模型仅在用户开启并同意后接收已推导的发现。支持 Home Assistant/MQTT、Grafana、只读 API 与 CSV/JSON 导出，默认拒绝外发流量。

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

- Apple Health、Whoop/Amazfit 插件、Garmin/Samsung 文件导入汇入 TimescaleDB
- 发现由普通统计计算，不依赖 AI 模型，每条附数据与计算过程
- 可选 Ollama 本地模型生成周报，云模型仅接收推导后的发现
- MCP 只读接入 Claude Code/Claude Desktop 查询自己的记录

## 适用场景

- 在自有服务器/NAS 上集中存放全年健康数据并按个人基线解读
- 将睡眠、活动、血液检查等指标发布到 Home Assistant 传感器
- 用 Grafana 对健康数据写自定义 SQL 图表
- 通过对话式 AI 客户端查询自己的健康记录

## 场景标签

 · 领域:健康/自托管数据平台

## 证据(README 行号)

> L147: The API stores every reading with the device it came from. The worker computes findings with plain statistics: tre
> L141: - **A weekly brief, if you want one.** A local model (Ollama) can summarize findings that were already computed. A
> L214: Optional layers stay off until you turn them on: local AI (`healthsave up --ai`), agents (`--agents`), an MQTT bro

## 星数曲线

```mermaid
xychart-beta
    title "umutkeltek/healthsave-observatory 星数(近 15 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 105 --> 118
    line [107, 106, 107, 108, 109, 111, 112, 111, 112, 113, 114, 115, 116, 117, 117]
```

2026-11-22 107 → 2026-12-21 117（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e234f4f552f6` · [字段定义](../../DATASET.md)*
