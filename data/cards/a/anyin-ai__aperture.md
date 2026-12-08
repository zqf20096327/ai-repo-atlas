# anyin-ai/aperture

⭐ 32 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/anyin-ai/aperture) · 个人维护

**品牌 AI 可见性监控与分析的自托管平台（尚无代码）**

面向品牌方探测 AI 系统对品牌的表述、度量 AI 爬虫与 AI 引荐在站点上的行为，并检查站点为这些系统提供的内容；目标是将探测结果转化为 brief、草稿、告警与 agent 会话。架构为 Bazel 多语言 monorepo：Java core-api（唯一公共 API 与 Postgres 写入方）、Python Temporal 探测与 agent 服务、Kafka/ClickHouse 分析、Rust collector 与 CLI、Go crawler/notifier、TypeScript mcp-server、Next.js 前端。当前仓库不含可运行代码，仅含决策、架构与前三份 spec，Docker Compose 单机为声明支持安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 探测 ChatGPT、Perplexity、Google AI Overviews 等系统中的品牌可见性
- BYOK 自托管：模型 key 归运行者所有
- 八服务五语言的 Bazel monorepo，Temporal 工作流 + Kafka/ClickHouse 流
- 当前仓库仅含规格文档，代码自 spec 000 起步

## 适用场景

- 监控品牌在各类 AI 回答中的呈现并生成改进行动项
- 度量站点收到的 AI 爬虫流量与 AI 引荐来源
- 自托管地用自有模型 key 运行品牌可见性分析

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Aperture probes what AI systems say about a brand, measures what AI crawlers and AI referrals do on its site, and ch
> L9: Nothing in this repository runs yet. It holds the decisions, the architecture, the delivery rules and the first thre
> L21: - **Self-hosted and open.** One machine with Docker Compose is a supported install. Model keys belong to whoever ru

## 星数曲线

```mermaid
xychart-beta
    title "anyin-ai/aperture 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-22", "2026-12-08"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-08 30 → 2026-12-08 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `19c8f6ff79fa` · [字段定义](../../DATASET.md)*
