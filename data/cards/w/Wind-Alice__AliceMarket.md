# Wind-Alice/AliceMarket

⭐ 283 · Python · 推送 2026-12-15 · [GitHub](https://github.com/Wind-Alice/AliceMarket) · [官网](https://market.windalice.com) · 组织维护 · 中文 README

**把万得金融数据与专家分析能力接入各类 AI Agent 的 Skill 市场**

通过 MCP 协议与 npx skills 安装方式，把万得（Wind）金融数据能力封装为一组可安装的 Skill：入口型的能力发现器、取数型的 wind-mcp-skill（search 找工具、call 取数，覆盖股票、基金/ETF、债券、期货、期权、宏观、公告新闻研报等），以及 Alice Agent 与 6 位领域专家的多轮分析能力；另收录约 70 个社区金融分析工作流（主线识别、财报解读、仓位管理、估值框架等）。数据类 Skill 需配置万得 API Key，Key 写入全局配置供所有 Skill 共用。手动运行 CLI 需要 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- wind-mcp-skill 采用 search→call 两步取数流程，Wind 上线新工具无需升级 Skill
- 6 位领域专家（经济研究、个股研究、行业研究、市场监测、会议、财富管理）支持多轮追问
- 入口 meta-skill 无需 API Key，按用户问题推荐并引导安装其他 Skill
- API Key 统一存入 ~/.wind-aifinmarket/config，所有万得 Skill 共用且升级不丢

## 适用场景

- 让 Claude 类 Agent 直接查询 A股/港股/美股行情、基金、期权与宏观数据
- 在对话中完成公司分析、财报点评、主题选股等综合金融分析
- 把估值、仓位管理、盘后复盘等金融工作流安装到自己的 Agent 里

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: > **Wind AliceMarket · 万得金融 Skill 市场** · 通过 MCP 协议把万得金融数据接入 AI Agent，一站式收录万得官方数据能力 + 社区金融分析工作流
> L19: |`wind-mcp-skill`|**访问万得 Wind 金融数据**：先 `search` 找工具、再 `call` 取数，覆盖 A 股 / 港股 / 美股及全球市场的股票、基金 / ETF / REITs、指数与板块、债券、
> L25: |`wind-alice`|**万得 Alice Agent 入口**：A2A 协议 + SSE 流式，跑 Alice 子 Skill（公司一页纸 / 财报点评 / 主题选股 / 基金分析 / 宏观债券信用分析等）做综合金融分析|

## 星数曲线

```mermaid
xychart-beta
    title "Wind-Alice/AliceMarket 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-31"]
    y-axis "stars" 243 --> 287
    line [246, 249, 250, 249, 250, 270, 271, 272, 273, 274, 275, 279, 280, 281, 284, 283, 283]
```

2026-12-02 246 → 2026-12-31 283（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `67070003832f` · [字段定义](../../DATASET.md)*
