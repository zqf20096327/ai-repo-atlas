# umutkeltek/healthsave-observatory

⭐ 118 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/umutkeltek/healthsave-observatory) · [官网](https://healthsave.app/for/self-hosters/?utm_source=github-observatory) · 个人维护

**自托管健康数据观测站：汇聚多源健康数据到自有服务器**

接收来自 HealthSave iPhone/Android 应用及 Garmin、Samsung 等导入的健康数据，写入自托管 PostgreSQL/TimescaleDB，每台设备数据独立保存、缺失日显示为空档而非补齐。提供 Web 仪表盘、REST API、Grafana 面板、Home Assistant/MQTT 传感器输出；Findings 用普通统计（趋势、离群值、信号关联）在本地计算，README 声明不需要 AI 模型。可选本地 Ollama 模型生成周报摘要，或通过 MCP 把记录只读接入 Claude Code/Desktop。要求 Docker 与 Compose v2，约 620 MB 内存占用，默认拒绝数据外发。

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

- Apple Health、Garmin/Samsung/Huawei 导入、Whoop/Amazfit 插件等多源数据汇入单一 TimescaleDB 记录
- Findings 基于个人历史用普通统计计算，无 AI 模型参与
- 可选 Ollama 本地模型生成周报；MCP 连接器只读接入 Claude Code/Desktop
- 本地优先、默认拒绝数据外发，提供 ntfy/Telegram 等消息通道与 CSV/JSON 导出

## 适用场景

- 把 Apple Health 等可穿戴数据集中到自己服务器长期保存
- 在 Home Assistant 或 Grafana 中使用个人健康信号
- 基于本人历史查看睡眠、血液指标等趋势与异常发现
- 让本地或云 LLM 只基于已计算的 findings 生成健康简报

## 场景标签

 · 领域:个人健康数据管理/自托管服务

## 证据(README 行号)

> L144: - **Your own AI.** In the Observatory folder on your server (`~/healthsave-observatory` if you followed Quick star
> L149: - **A weekly brief, if you want one.** A local model (Ollama) can summarize findings that were already computed. A
> L177: - **Memory:** about 620 MB in use after an hour. A machine with 2 CPU cores and 4 GB is comfortable; only a local 

## 星数曲线

```mermaid
xychart-beta
    title "umutkeltek/healthsave-observatory 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-27", "2026-12-28"]
    y-axis "stars" 106 --> 119
    line [107, 108, 109, 111, 112, 111, 112, 113, 114, 115, 116, 117, 118, 118]
```

2026-11-29 107 → 2026-12-28 118（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `568ed1e66829` · [字段定义](../../DATASET.md)*
