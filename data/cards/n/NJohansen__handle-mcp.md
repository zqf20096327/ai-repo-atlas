# NJohansen/handle-mcp

⭐ 191 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/NJohansen/handle-mcp) · [官网](https://handlemcp.dk) · 个人维护

**让 AI agent 在丹麦三家超市比价并填充购物车的 MCP 服务器**

面向 Claude、ChatGPT、Grok、Codex 等 MCP 客户端的 Python MCP 服务器，接入 nemlig.com、BilkaToGo 与 REMA 1000 三家丹麦超市：读取本周特价与食谱，按预算规划一周餐食，对整张购物清单在三家门店比价（含包装规格、运费与起送门槛），并将商品填入最便宜门店的购物车。服务器不执行下单与支付，需用户自行到门店结算；通过 uvx 运行，匿名遥测默认关闭、需用户同意。使用门店私有网站 API，非官方项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 MCP 工具：商品/食谱搜索、特价读取、营养信息、跨店比价、购物车写入
- compare_basket 按含运费总价从低到高排序三家门店
- 仅写入购物车/购物清单，无下单与支付代码并有测试防回归
- 遥测默认关闭，提供 on/off/status 命令与环境变量覆盖

## 适用场景

- 给 agent 一个月度食品预算，让它按特价规划一周餐食
- 对比三家丹麦超市的整单价格后选最便宜的门店下单
- 查询本周特价与免费赠品、最便宜的配送时段

## 场景标签

 · 领域:生活服务/AI agent 工具

## 证据(README 行号)

> L14: An MCP server for Claude, ChatGPT, Grok, Codex or any other agent. It reads the offers, plans the week on your budg
> L37: - An MCP client, Grok, Claude Code, Claude Desktop or Codex etc.
> L26: 1. **Plan.** Give your agent a budget. It reads this week's offers and the recipes, and plans the meals around them

## 星数曲线

```mermaid
xychart-beta
    title "NJohansen/handle-mcp 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 58 --> 203
    line [70, 113, 125, 134, 142, 144, 151, 152, 154, 155, 157, 159, 160, 162, 163, 164, 165, 167, 168, 171, 180, 184, 186, 188, 191, 191]
```

2026-11-08 70 → 2026-12-08 191（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `af2005c42116` · [字段定义](../../DATASET.md)*
