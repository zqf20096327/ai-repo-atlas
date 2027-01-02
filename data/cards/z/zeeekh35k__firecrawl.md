# zeeekh35k/firecrawl

⭐ 538 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/zeeekh35k/firecrawl) · [官网](https://zeeekh35k.github.io/firecrawl/) · 个人维护 · 中文 README

**给 AI Agent 用的网页抓取基础设施：网页转 LLM 可用内容**

将任意 URL 或整站抓取并转换为干净的 Markdown/JSON/HTML，供 LLM 与 RAG 使用，提供 scrape、crawl、map、search、extract、batch 六类操作。部署方式为自托管 Docker Compose（Postgres + Redis + Playwright service + API），并提供 Python/JS SDK 与 CLI 接入。许可证为 AGPL-3.0。README 未提及托管服务计费或模型训练相关内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六类操作：scrape/crawl/map/search/extract/batch
- extract 支持按 schema 结构化抽取
- 自托管 docker compose 一键部署（Postgres/Redis/Playwright/API）
- 提供 Python、JS/TS SDK 与 CLI

## 适用场景

- 为 RAG 知识库抓取网页并转成 Markdown
- 按 schema 从页面结构化抽取字段
- 批量爬取整站内容供 LLM 处理

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: # firecrawl · 给 AI Agent 用的网页数据基础设施
> L15: Firecrawl 是**给 AI Agent 用的网页数据基础设施**：把任何 URL / 站点抓成干净 Markdown / JSON，供 LLM 与 RAG 使用。

## 星数曲线

```mermaid
xychart-beta
    title "zeeekh35k/firecrawl 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 537 --> 542
    line [541, 538, 538]
```

2026-12-26 541 → 2027-01-02 538（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `99c4a73ba7f2` · [字段定义](../../DATASET.md)*
