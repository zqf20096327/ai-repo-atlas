# NJohansen/handle-mcp

⭐ 171 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/NJohansen/handle-mcp) · [官网](https://handlemcp.dk) · 个人维护

**给 AI agent 提供丹麦三家超市比价与购物车填充的 MCP server**

面向丹麦用户的 MCP 服务器，让 Claude、Grok、Codex 等 MCP 客户端接入 nemlig.com、BilkaToGo、REMA 1000 三家超市的网站接口：读取本周特价、按预算和食谱规划一周餐食、对整份清单在三家店比价（含包装规格、配送费、起送额），并用用户自己的登录填充最便宜店铺的购物车。服务器不下单不付款，支付由用户自行完成；采用 uv/uvx 运行，匿名遥测默认关闭、需用户确认。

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

- 提供 13 类 MCP 工具：商品/食谱搜索、营养查询、整篮比价、购物车数量设置、配送时段查询
- compare_basket 在三家店比价并含配送费与起送额，按最低价排序
- 只能写购物车，无下单与付款代码（有测试拦截）
- 匿名遥测默认关闭，可 CLI 或环境变量开关

## 适用场景

- 按月度食品预算让 agent 规划一周餐食并填充购物车
- 查询本周特价与赠品
- 比较三家店铺同一份购物清单的总价与最便宜配送时段

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L13: **Let your AI agent shop at nemlig.com, BilkaToGo and REMA 1000.**
> L14: An MCP server for Claude, Grok or Codex. It reads the offers, plans the week on your budget and fills the cheapest 
> L37: - An MCP client, Grok, Claude Code, Claude Desktop or Codex etc.

## 星数曲线

```mermaid
xychart-beta
    title "NJohansen/handle-mcp 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 60 --> 181
    line [70, 113, 125, 134, 142, 144, 151, 152, 154, 155, 157, 159, 160, 162, 163, 164, 165, 167, 168, 171]
```

2026-11-08 70 → 2026-11-30 171（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `21bee9050a3b` · [字段定义](../../DATASET.md)*
