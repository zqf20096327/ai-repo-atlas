# LetsFG/LetsFG

⭐ 2,348 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/LetsFG/LetsFG) · [官网](https://letsfg.co) · 组织维护

**供 AI agent 搜索并代订机票酒店的 MCP 服务与 API**

LetsFG 提供机票与酒店搜索及代订服务：用户在 ChatGPT、Claude 等 agent 中发起查询，服务返回三个选项，用户批准后由其预订代理以用户名义下单，确认后才扣款。覆盖航班比价、行李与全程费用计算、准点率查询、酒店比价、延误追踪与改签建议。接入方式包括 ChatGPT 官方应用、Claude 目录连接器、MCP server（OAuth/PKCE）与面向开发者的 REST API（含免费沙箱）。README 标注为开源排名代码、MIT 许可，预订与支付在 letsfg.co 侧进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 MCP server（https://letsfg.co/mcp）供 ChatGPT、Claude、Cursor 等 MCP 客户端接入
- 提供开发者 REST API 与免费沙箱（模拟端到端预订）
- 航班搜索覆盖多区域航司清单，输出三个候选选项并附理由
- OAuth 动态客户端注册与 PKCE，每用户一个 token 覆盖搜索与预订

## 适用场景

- 在 ChatGPT 或 Claude 中用自然语言查询并代订机票酒店
- 对比同一酒店在订房平台与 LetsFG 的价格
- 为自有应用或 agent 集成航班/酒店搜索预订 API

## 场景标签

 · 领域:旅行预订

## 证据(README 行号)

> L194: **Building an agent or an app?** Use the MCP server at `https://letsfg.co/mcp`, the same one ChatGPT and Claude us
> L200: **Building a high-volume product?** Use the Developer API: REST search, booking and hotels, with a free sandbox

## 星数曲线

```mermaid
xychart-beta
    title "LetsFG/LetsFG 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2293 --> 2353
    line [2298, 2301, 2302, 2306, 2305, 2308, 2313, 2315, 2317, 2319, 2321, 2325, 2326, 2331, 2332, 2334, 2336, 2339, 2344, 2345, 2346, 2348, 2348]
```

2026-11-25 2,298 → 2026-12-24 2,348（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `66747cbd5d6d` · [字段定义](../../DATASET.md)*
