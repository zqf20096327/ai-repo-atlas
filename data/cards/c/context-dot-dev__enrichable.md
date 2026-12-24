# context-dot-dev/enrichable

⭐ 330 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/context-dot-dev/enrichable) · [官网](https://www.enrichable.io) · 组织维护

**开源 AI 表格：用提示词找线索并联网逐行充实数据**

一个会自我充实的电子表格应用：用户用自然语言描述目标公司或人群生成行，再为每列输入英文问题，系统在实时网络上检索每一行（定价页、CEO、技术栈、工作邮箱等），答案附带来源与置信度。技术栈为 Next.js 16/React 19/Neon Postgres，表格公式在浏览器本地执行，导出支持 CSV/Excel/JSON，另提供 MCP server 供 MCP 客户端读写表格。数据检索依赖 Context.dev API，推理依赖 OpenAI，均需用户自带 key。可在线使用或 Vercel 自托管，每工作区上限 1,000 张表、每表 1,000 行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提示词生成线索列表，按域名去重
- AI 研究列对每一行做实时网络检索并保留来源链接
- 工作邮箱瀑布：按用户排序依次尝试 Hunter、Prospeo、Apollo、QuickEnrich、ContactOut
- 内置 MCP server，可被 MCP 客户端读取、编辑与充实表格

## 适用场景

- 从一句话描述生成销售线索清单
- 对公司列表逐行调研定价页、CEO、技术栈
- 批量查找并验证工作邮箱
- 为每行数据生成个性化邮件草稿或品牌 PDF

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L25: **Enrichable is an open-source AI spreadsheet for data enrichment.** Describe the companies or people you want and 
> L43: 2. **Add AI columns.** Ask a question and reference other columns with `{{Website}}`. Enrichable picks the operatio
> L46: Context.dev handles the web (search, scraping, company and people data). OpenAI does the reasoning. TypeSafe makes 

## 星数曲线

```mermaid
xychart-beta
    title "context-dot-dev/enrichable 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 299 --> 332
    line [301, 309, 310, 312, 313, 315, 316, 318, 319, 320, 323, 324, 325, 326, 327, 328, 329, 330]
```

2026-11-25 301 → 2026-12-24 330（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `999ca0b6df67` · [字段定义](../../DATASET.md)*
