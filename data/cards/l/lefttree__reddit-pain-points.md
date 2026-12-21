# lefttree/reddit-pain-points

⭐ 10 · Python · MIT · 推送 2026-02-04 · [GitHub](https://github.com/lefttree/reddit-pain-points) · 个人维护

**为创业者挖掘 Reddit 用户痛点并生成产品创意的仪表盘**

抓取 12+ 个目标 subreddit 的帖子和评论，按 31 个痛点关键词（"I wish"、"need a tool" 等）过滤后交给 LLM 分析，提取痛点、受众、市场规模与解决方案，并按互动×严重度×市场潜力的复合分排序，通过 React 仪表盘展示、筛选和导出 CSV/JSON。提供无需 API key 的 Demo 模式；无 Reddit 凭证也可用公共 API 抓取，仅需一个 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12+ subreddit 抓取与 31 个痛点关键词匹配
- Claude 或 Gemini 自动检测，提取结构化痛点洞察
- 复合评分排序（互动×严重度×市场潜力）
- FastAPI 后端 + React 19/Vite/Tailwind 仪表盘，提供 REST API 与 Swagger 文档

## 适用场景

- 创业前验证目标用户是否真的有这个痛点
- 定期抓取 SaaS/独立开发者社区寻找产品机会
- 按类别和分数筛选高潜力的工具类需求

## 场景标签

`数据分析` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L13: - Uses AI to extract structured insights (pain point, audience, market size, solutions)
> L23: 3. **Analyzes** each match with Google Gemini to extract structured insights
> L31: - [x] 🤖 **AI Analysis** — Claude or Gemini extracts pain points, audiences, solutions, market estimates

## 星数曲线

```mermaid
xychart-beta
    title "lefttree/reddit-pain-points 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `4d4b295d46a8` · [字段定义](../../DATASET.md)*
