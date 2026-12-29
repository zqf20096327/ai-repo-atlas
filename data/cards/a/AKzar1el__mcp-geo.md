# AKzar1el/mcp-geo

⭐ 72 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/AKzar1el/mcp-geo) · [官网](https://geo-mcp.digestseo.com/audit) · 个人维护

**自托管 MCP 服务器：监测品牌在 AI 回答中的曝光与引用**

一个免费、可自托管的 MCP 服务器（TypeScript / Cloudflare Workers），用于测量品牌在多家 AI 回答界面中的提及与引用情况，面向 SEO 从业者与代理机构。工作流：track_brand 注册品牌并生成起始问题（建议替换为独立的买家提问以避免偏差），refresh_brand 执行扫描（预览模式不发请求），check_visibility 查看分引擎得分与证据，compare_competitors 做竞品份额对比，get_observation_evidence 检查存储的原始观察。扫描使用用户自己的 provider API key 并可能产生费用；结果为时点采样而非排名保证。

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

- track_brand / refresh_brand / check_visibility 等 MCP 工具链，支持 stdio 本地运行
- 分引擎得分、覆盖度、分数不确定性区间与提示词集可比性检查
- 竞品提及份额按引擎分解，附证据样本引用
- 区分『答案中被提及』与『答案含品牌链接』两类观测

## 适用场景

- 审计品牌在 ChatGPT、Claude、Gemini、Perplexity 等回答中的曝光情况
- 与竞品按引擎对比提及份额，发现引擎级覆盖缺口
- 为 SEO/GEO 报告提供可核查的证据样本与历史趋势

## 场景标签

 · 领域:SEO/AI 可见性监测

## 证据(README 行号)

> L16: **mcp-geo** is a free, self-hostable MCP server for measuring brand mentions and, where providers return them, sour
> L22: **Your first local scan, after connecting the stdio MCP server:**
> L54: Runs locally over stdio with your own API keys. Brands, scan history, and cached responses are stored on your machi

## 星数曲线

```mermaid
xychart-beta
    title "AKzar1el/mcp-geo 星数(近 16 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 58 --> 74
    line [59, 60, 62, 64, 65, 66, 67, 70, 68, 66, 68, 69, 72, 73, 72, 72]
```

2026-11-30 59 → 2026-12-29 72（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d9c1c999b3f9` · [字段定义](../../DATASET.md)*
