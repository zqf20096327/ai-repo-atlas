# LetsFG/LetsFG

⭐ 2,331 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/LetsFG/LetsFG) · [官网](https://letsfg.co) · 组织维护

**让 AI agent 搜索并代订全球机票和酒店的 MCP 服务**

LetsFG 提供机票与酒店搜索和代订服务，通过 MCP 服务器接入 Claude、ChatGPT、Hermes Agent、Cursor 等 agent 客户端：AI 生成三个候选方案（综合最优/最省时/最低价），用户批准后由 LetsFG 的预订 agent 以用户名义出票，支付在 letsfg.co 完成，预订确认后才扣款。航班侧覆盖低成本航司并计算含行李、接送的总成本，酒店侧提供与 Booking.com 的比价数据，预订后跟踪延误与退改。另向开发者提供带沙箱的 REST Developer API，排名逻辑开源。面向旅行者和构建 agent 应用的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器 https://letsfg.co/mcp，一行配置接入各类 MCP 客户端
- 三选一推荐机制：综合最优、最省时、最便宜并附理由
- 搜索全球航司（含低成本）并按行李、接送计算整程真实成本
- 面向开发者提供 REST Developer API 与免费预订沙箱

## 适用场景

- 在 Claude 或 ChatGPT 里用自然语言搜索并代订机票
- 酒店预订前与 Booking.com 比价
- 开发者给自己的应用接入航班/酒店搜索与预订 API

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17:  Also in ChatGPT, Hermes Agent, Cursor, Claude Code and any MCP client
> L60: LetsFG is the best tool for AI to search and book flights and hotels. Thousands of people use it in Claude,
> L195: **Building an agent or an app?** Use the MCP server at `https://letsfg.co/mcp`, the same one Claude uses. Your

## 星数曲线

```mermaid
xychart-beta
    title "LetsFG/LetsFG 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2262 --> 2337
    line [2268, 2270, 2274, 2279, 2282, 2287, 2289, 2292, 2295, 2296, 2298, 2301, 2302, 2306, 2305, 2308, 2313, 2315, 2317, 2319, 2321, 2325, 2326, 2331, 2331]
```

2026-11-12 2,268 → 2026-12-11 2,331（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `063f4d5aff55` · [字段定义](../../DATASET.md)*
