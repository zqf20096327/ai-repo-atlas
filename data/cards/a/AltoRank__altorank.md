# AltoRank/altorank

⭐ 25 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/AltoRank/altorank) · [官网](https://altorank.co) · 组织维护

**自托管 AI SEO 内容引擎：关键词研究到事实核查文章**

开源的 SEO 内容生产平台：对关键词做研究与 SERP 分析，生成文章并打分、事实核查（无来源的数字被标记给审阅者），支持 Markdown/HTML 导出与 13 个 CMS 适配器（未端到端验证）。核心机制是发布门禁：任何发布须经具名人员批准或其设置的自动批准规则，Agent 经 MCP/agent API 可起草但无批准或发布的调用。自托管需 Node 22+、Supabase、Anthropic API key 等，AGPL-3.0，另有托管版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 关键词研究→草稿→打分→事实核查的文章生成流程
- 发布须有具名人员批准记录，Agent 无法批准或发布
- MCP server 与 agent API 供 AI 助手驱动研究与起草
- 35 种语言区域与 10 个 CMS 平台的 13 个适配器

## 适用场景

- 自托管管理站点的 SEO 内容生产流程
- 让 AI 助手通过 MCP 生成文章草稿进入人工审阅队列
- 跟踪文章收录与排名并同步 Search Console/Bing 数据

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **An open-source alternative to Outrank and Jasper.** AltoRank researches a
> L96: |Article generation|research → draft → score → fact-check|
> L182: - `ANTHROPIC_API_KEY`

## 星数曲线

```mermaid
xychart-beta
    title "AltoRank/altorank 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 11 --> 26
    line [12, 17, 18, 19, 20, 21, 22, 23, 25, 25]
```

2026-12-13 12 → 2026-12-26 25（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9c982784db76` · [字段定义](../../DATASET.md)*
