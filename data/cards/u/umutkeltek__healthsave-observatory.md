# umutkeltek/healthsave-observatory

⭐ 112 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/umutkeltek/healthsave-observatory) · [官网](https://healthsave.app/for/self-hosters/?utm_source=github-observatory) · 个人维护

**自托管健康数据仪表盘：聚合多设备记录并本地计算发现**

为 HealthSave iPhone 应用配套的自托管服务器与仪表盘：通过 iPhone 应用同步 Apple Health，辅以 Whoop/Amazfit 直接插件和 Garmin/Samsung 等文件导入，统一写入本机 TimescaleDB，每台设备数据独立保留。Worker 用普通统计计算趋势、异常值、信号间关联和恢复分，不依赖 AI 模型。可选择性接入本地模型（Ollama）生成周报摘要，或经 MCP 将记录以只读方式连接 Claude Code/Claude Desktop。默认拒绝出站流量，提供 Docker 镜像与 npm/脚本/源码多种安装方式；完整历史回填与自动同步需购买 HealthSave Pro（一次性）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Apple Health 同步 + Whoop/Amazfit 插件 + Garmin/Samsung 文件导入，统一 TimescaleDB 记录
- 发现由普通统计计算，无需 AI 模型；可选 Ollama 本地模型生成周报
- 经 MCP 只读连接 Claude Code / Claude Desktop 查询自己的数据
- local-first、默认拒绝出站，原始数据不经 HealthSave 服务器

## 适用场景

- 在自建服务器上集中管理 Apple Watch 与多设备健康数据
- 对照个人基线查看睡眠、活动、血液指标的发现
- 通过 Home Assistant/MQTT/Grafana 消费健康信号
- 用本地 LLM 生成每周健康简报而不上传原始数据

## 场景标签

 · 领域:个人健康数据/自托管

## 证据(README 行号)

> L145: The API stores every reading with the device it came from. The worker computes findings with plain statistics: tre
> L139: - **A weekly brief, if you want one.** A local model (Ollama) can summarize findings that were already computed. A

## 星数曲线

```mermaid
xychart-beta
    title "umutkeltek/healthsave-observatory 星数(近 13 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 101 --> 113
    line [102, 103, 104, 105, 106, 107, 106, 107, 108, 109, 111, 112, 112]
```

2026-11-06 102 → 2026-12-06 112（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `c7f615f39c2f` · [字段定义](../../DATASET.md)*
