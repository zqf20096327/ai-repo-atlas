# umutkeltek/healthsave-observatory

⭐ 115 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/umutkeltek/healthsave-observatory) · [官网](https://healthsave.app/for/self-hosters/?utm_source=github-observatory) · 个人维护

**自托管健康数据观测台：聚合多源健康数据并给出基线对照分析**

面向拥有 iPhone 健康数据与可穿戴设备的个人用户：通过 HealthSave iPhone 应用、早期可穿戴插件与 Garmin/Samsung 文件导入，把睡眠、活动、血液检测等读数汇总到自托管 TimescaleDB 单一记录中，各设备数据保持分离、缺数显示为空隙。每项读数与个人近期历史基线对照，用普通统计计算趋势、离群值、信号关联与恢复分。提供 Web 仪表盘、Grafana、只读 API 与 CSV/JSON 导出，可选本地 Ollama 模型生成周报，默认拒绝数据外发。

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

- Apple Health、Whoop/Amazfit 插件、Garmin/Samsung 文件导入汇聚为 TimescaleDB 单一记录
- 读数对照个人基线而非人群均值，计算过程与数值透明展示
- MCP 只读接口可让 Claude Code/Claude Desktop 查询个人记录
- 默认拒绝出站（default-deny egress），原始数据不出服务器

## 适用场景

- 把 Apple Watch、 Garmin 等多设备数据汇总到自建服务器的统一记录
- 查看睡眠、心率、血液指标相对于自己近期基线的趋势与异常
- 通过 Home Assistant、MQTT 或 Grafana 接入自有数据流
- 让本地大模型基于已计算的发现生成每周健康简报

## 场景标签

 · 领域:个人健康数据/自托管应用

## 证据(README 行号)

> L145: The API stores every reading with the device it came from. The worker computes findings with plain statistics: tre
> L139: - **A weekly brief, if you want one.** A local model (Ollama) can summarize findings that were already computed. A

## 星数曲线

```mermaid
xychart-beta
    title "umutkeltek/healthsave-observatory 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 104 --> 116
    line [105, 106, 107, 106, 107, 108, 109, 111, 112, 111, 112, 113, 114, 115, 115]
```

2026-11-18 105 → 2026-12-17 115（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `021ca40854fc` · [字段定义](../../DATASET.md)*
