# AKzar1el/mcp-geo

⭐ 81 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AKzar1el/mcp-geo) · [官网](https://digestseo.com/geo-mcp/) · 个人维护

**自托管 MCP 服务器：测量品牌在七个 AI 回答界面的可见性**

一个可自托管的 MCP 服务器（MIT 许可，TypeScript 编写），用于测量品牌提及、提供商返回的来源链接与竞品可见性，覆盖七个 AI 回答界面。支持本地 SQLite 运行或部署到 Cloudflare Workers（D1）。服务器存储证据供后续分析；实时扫描使用用户自行配置的提供商 API key，可能产生费用。核心工具链包括 track_brand、refresh_brand、check_visibility、get_citations、get_content_gaps、compare_competitors、get_observation_evidence 等，并输出覆盖缺口、分数不确定区间与提示词集可比性告警等审计辅助字段。无 key 时可进行工具发现与合成演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖七个 AI 回答界面的品牌提及与来源链接测量
- 基于存储证据的审计：来源 URL 摘录、提及份额按引擎分解、内容缺口分析
- 分数不确定区间、覆盖率与未测量原因等字段区分缺失证据与零分
- 支持本地 stdio+SQLite 或 Cloudflare Workers+D1 自托管

## 适用场景

- 跟踪品牌在 ChatGPT、Gemini 等 AI 回答中的出现情况
- 对比自家与竞品在各 AI 界面的提及份额
- 为 AEO/GEO 审计留存可回溯的证据记录

## 场景标签

 · 领域:AI 搜索可见性监测/SEO 工具

## 证据(README 行号)

> L3: Self-hostable, MIT-licensed MCP server for measuring brand mentions, provider-returned source links and competitor v
> L73: Runs locally over stdio with your own API keys. Brands, scan history, and cached responses are stored on your machi

## 星数曲线

```mermaid
xychart-beta
    title "AKzar1el/mcp-geo 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 58 --> 83
    line [60, 62, 64, 65, 66, 67, 70, 68, 66, 68, 69, 72, 73, 72, 76, 75, 81, 81]
```

2026-12-04 60 → 2027-01-02 81（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `40448b53f3d8` · [字段定义](../../DATASET.md)*
