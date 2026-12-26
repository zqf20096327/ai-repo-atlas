# taranis-ai/taranis-ai

⭐ 1,259 · Python · EUPL-1.2 · 推送 2026-12-24 · [GitHub](https://github.com/taranis-ai/taranis-ai) · [官网](https://taranis.ai/) · 组织维护

**OSINT 情报平台：采集多源资讯，AI 增强后由分析师生成报告**

开源网络情报（OSINT）工具：worker 从网站、RSS/Atom、Mastodon、MISP 等来源采集未结构化新闻条目，用 NLP 与 AI 自动增强内容质量，分析人员将其整理为结构化报告并生成 PDF 等成品发布。架构由 Nginx 入口、Flask 前端、核心 REST API、RQ worker 组成，依赖 PostgreSQL/SQLite、Redis 与 Centrifugo，生产部署提供 docker compose 指南；启用 NLP 功能需 16GB 内存、4 核 CPU、50GB 磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | EUPL-1.2 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从网站、RSS/Atom、Mastodon、MISP、Request Tracker 等多源采集新闻条目
- NLP 与 AI 自动增强与富化采集内容
- 分析师将未结构化新闻转为结构化报告，输出 PDF 等多格式成品
- 实例间及与 MISP 的 Story 级共享（实验性）

## 适用场景

- 持续采集并汇总多来源开源情报
- 将采集到的未结构化新闻整理为结构化威胁情报报告
- 通过 MISP 与其他实例协作共享情报故事

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Taranis AI is an advanced Open-Source Intelligence (OSINT) tool, leveraging Artificial Intelligence to revolutionize
> L56: * AI-Enhanced Analysis: Utilizes Artificial Intelligence and Natural Language Processing to automatically enhance a
> L58: * Optional Analyst Chat: Provides persistent, per-user conversations that can answer general questions or search th

## 星数曲线

```mermaid
xychart-beta
    title "taranis-ai/taranis-ai 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 1246 --> 1260
    line [1247, 1248, 1249, 1250, 1252, 1253, 1254, 1255, 1257, 1256, 1257, 1259, 1259]
```

2026-11-27 1,247 → 2026-12-26 1,259（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `041f4a197948` · [字段定义](../../DATASET.md)*
