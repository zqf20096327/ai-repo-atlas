# Nuclear-Marmalade/dataforge

⭐ 67 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/Nuclear-Marmalade/dataforge) · [官网](https://nuclearmarmalade.com) · 个人维护

**给开发者免费补充企业业务数据的开源数据富化引擎**

FORGE 以 PostgreSQL 表为输入，填充企业数据的空白字段：邮箱、技术栈、SSL 状态、网站速度、行业分类、健康评分与痛点。通过六层邮箱抽取、SMTP RCPT TO 验证、网站抓取、政府数据导入（FCC ULS、NPI Registry、SAM.gov）等轨道工作；AI 轨道通过本地 Ollama 运行 Gemma 生成摘要与分类，无需 API 费用。写入采用 COALESCE 只更新空字段，支持检查点续跑与回滚，并提供 MCP 集成供 Claude 调用五个工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 层邮箱抽取与 SMTP RCPT TO 无邮件验证
- 三个政府数据导入源（FCC ULS/NPI/SAM.gov）
- 本地 Ollama 运行 Gemma 做 AI 富化，无 API 成本
- MCP 集成：forge_discover/enrich_record/stats/search/export 五个工具

## 适用场景

- 从零补充本地 PostgreSQL 中的企业联系人与技术栈数据
- 抓取企业官网公开页面生成合作联系人清单电子表格
- 通过 MCP 在 Claude 中直接查询与导出富化结果

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L21: Point FORGE at a PostgreSQL table of businesses and it fills in the blanks: emails, tech stacks, SSL status, site s
> L40: **Local AI enrichment** (via Ollama): business summaries, industry classification, health scores, pain points. No A
> L65: 1. **Web scraping track** -- emails, tech stack, SSL, CMS, site speed. No LLM needed. ~16K records/hr with 4 worker

## 星数曲线

```mermaid
xychart-beta
    title "Nuclear-Marmalade/dataforge 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 58 --> 68
    line [59, 61, 62, 64, 66, 67, 67]
```

2026-11-27 59 → 2026-12-26 67（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `54117210fc69` · [字段定义](../../DATASET.md)*
