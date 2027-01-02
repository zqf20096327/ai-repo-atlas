# Mocas-12/ai-model-rankings

⭐ 31 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Mocas-12/ai-model-rankings) · [官网](https://ai-model-rankings.streamlit.app/) · 个人维护 · 中文 README

**基于 OpenRouter 数据的实时大模型战力榜水墨风仪表盘**

纯前端（backendless）的 Streamlit/ECharts 仪表盘：并发拉取 12 个 OpenRouter 公开端点，归一化后渲染用量 Top12、能力维度冠军、性价比与速度散点图、30 天趋势、厂商份额、分榜单与黑马模型等 7 图 + 卡片与表格；每日 CI 用 git 快照记录官方标价生成降价榜。无需 API key，每 5 分钟自动刷新，提供模型对比、成本计算器与水墨风分享卡片，可静态托管或部署到 Streamlit Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 400+ 在线模型的 24h 真实用量与请求数榜单
- 性价比散点（每请求成本 vs 智能指数）与 P50 延迟-吞吐散点
- 每日 CI 记录官方标价，生成 30 天降价榜，静态站点无后端
- ?vs= 参数的双模型对比、免费模型榜与中美模型对决

## 适用场景

- 选模型时对比用量、价格、速度与能力指数
- 观察各厂商市场份额与任务支出的周度变化
- 关注最近 14 天上线的新模型与周涨幅黑马

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Real-time AI model power rankings on an ink-wash dashboard (水墨风大模型实时战力榜) — usage, benchmarks, price-performance, sp
> L48: 1. The browser fetches 12 public OpenRouter endpoints concurrently (3-way pool, empty-payload & network retries).
> L51: 4. A daily CI job commits official list prices (plus `costPerRequest`) into `data/snapshots/` and derives `data/pri

## 星数曲线

```mermaid
xychart-beta
    title "Mocas-12/ai-model-rankings 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 25 --> 32
    line [26, 27, 28, 29, 30, 31, 31]
```

2026-12-04 26 → 2027-01-02 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `17e02617b0cc` · [字段定义](../../DATASET.md)*
