# LetsFG/LetsFG

⭐ 2,325 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/LetsFG/LetsFG) · [官网](https://letsfg.co) · 组织维护

**让 AI 助手搜索并代订机票酒店的服务（MCP+API）**

LetsFG 是一个面向旅行者的机票酒店搜索与代订服务：用户在 Claude、ChatGPT、Hermes Agent 等客户端中对话提出需求，服务返回三个精选方案（综合最佳/最便利/最便宜），用户批准后代为完成预订，出票后跟踪延误取消并提供改签选项。接入方式包括 claude.ai 目录一键连接、Claude Code/ChatGPT/Hermes 的 MCP 配置、任意 MCP 客户端，以及带免费沙箱的 REST 开发者 API；覆盖全球航司并支持 15 种语言，支付在 letsfg.co 网站上完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 MCP server（letsfg.co/mcp）与 REST Developer API（含免费沙箱）
- 搜索全球航司含廉航，支持拆分票、多城、灵活日期与价格监控
- 整个行程定价：行李、接送与进城交通计入总成本
- 排名逻辑开源于 sdk/js/src/ranking.ts，MIT 许可

## 适用场景

- 用 Claude 或 ChatGPT 对话查询并预订机票酒店
- 为自建 agent 接入航班酒店搜索与预订能力
- 高频出行业务通过 Developer API 集成预订流程

## 场景标签

 · 领域:旅行/预订服务

## 证据(README 行号)

> L60: LetsFG is the best tool for AI to search and book flights and hotels. Thousands of people use it in Claude,
> L123: You press Approve and a LetsFG booking agent buys the ticket or room in your name and sends the confirmation.
> L195: **Building an agent?** Use the MCP server at `https://letsfg.co/mcp`, the same one Claude uses: OAuth with

## 星数曲线

```mermaid
xychart-beta
    title "LetsFG/LetsFG 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2175 --> 2338
    line [2188, 2251, 2259, 2264, 2268, 2270, 2274, 2279, 2282, 2287, 2289, 2292, 2295, 2296, 2298, 2301, 2302, 2306, 2305, 2308, 2313, 2315, 2317, 2319, 2321, 2325]
```

2026-11-07 2,188 → 2026-12-07 2,325（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `54ba55d966d5` · [字段定义](../../DATASET.md)*
