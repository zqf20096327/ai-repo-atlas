# umutkeltek/healthsave-observatory

⭐ 117 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/umutkeltek/healthsave-observatory) · [官网](https://healthsave.app/for/self-hosters/?utm_source=github-observatory) · 个人维护

**自托管健康数据观测台：汇聚 Apple Health 等数据入自有服务器**

自托管健康数据仓库：接收来自配套 iPhone/Android 应用的 Apple Health、Health Connect 数据，以及 Whoop/Amazfit 插件、Garmin/Samsung 等文件导入，统一写入 TimescaleDB（PostgreSQL）规范记录，各设备数据不混合、缺数日显示为空缺。提供 Web 仪表盘、REST API、Grafana、Home Assistant MQTT 传感器；用普通统计计算趋势、离群点与恢复分，不需要 AI 模型；可选本地模型（Ollama）生成每周简报。需一台常开的 2 核 4GB 机器与 Docker，约 620MB 内存、10GB 磁盘。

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

- 多源健康数据写入自有服务器上的 TimescaleDB，设备记录相互分离
- 发现（trends/outliers/links）由普通统计计算，无需 AI 模型
- 默认拒绝外发（default-deny egress），原始读数不经 HealthSave 服务器
- 通过 MCP 只读连接 Claude Code/Claude Desktop，可配 Ollama 生成简报

## 适用场景

- 把 Apple Health 健康数据导入自己的 Home Assistant 与 Grafana
- 用自己的历史做基线查看睡眠、HRV、血液指标趋势与异常
- 将 23andMe 基因数据与 ClinVar 在本地比对
- 让本地 AI 只读查询自己的健康记录生成周报

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L155: The API stores every reading with the device it came from. The worker computes findings with plain statistics: tre
> L149: - **A weekly brief, if you want one.** A local model (Ollama) can summarize findings that were already computed. A
> L175: - Docker with Compose v2, installed and running. Docker Desktop includes both; on Linux, Docker Engine does.

## 星数曲线

```mermaid
xychart-beta
    title "umutkeltek/healthsave-observatory 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 108 --> 119
    line [109, 111, 112, 111, 112, 113, 114, 115, 116, 117, 118, 117, 117]
```

2026-12-02 109 → 2027-01-01 117（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `64feb91c2115` · [字段定义](../../DATASET.md)*
