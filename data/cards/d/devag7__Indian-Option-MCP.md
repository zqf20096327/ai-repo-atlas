# devag7/Indian-Option-MCP

⭐ 35 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/devag7/Indian-Option-MCP) · [官网](https://www.npmjs.com/package/indian-option-mcp) · 个人维护

**面向 MCP 客户端的印度期权数据与策略分析服务器**

免费开源的 MCP 服务器，为 NSE 期货期权提供 36 个工具：实时期权链、Black-Scholes Greeks、隐含波动率、34 种预置策略构建、OI/最大痛点/PCR/GEX 分析、仓位与保证金估算。数据经四级来源自动降级（NSE v3 API、旧 API、实时衍生品数据流、官方 bhavcopy 存档），在 NSE 拦截网络或非交易时段仍可返回数据并标注是否为日终数据。无需 API key，仅依赖 Node.js 20+，可配置进 Claude Desktop、Cursor、VS Code 等 MCP 客户端。不下单、不构成投资建议。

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

- 36 个工具覆盖期权链、Greeks、34 种策略、OI/GEX、IV 与 HV 对比
- 四级数据源自动降级，NSE 拦截 IP 或盘后仍可响应（回退日终 bhavcopy 并求解 IV）
- 无需 API key 与账户，仅依赖 Node.js 20+
- 支持 Claude Code、Cursor、VS Code、Claude Desktop 等 MCP 客户端配置

## 适用场景

- 在 Claude 里用自然语言查询 NIFTY/BANKNIFTY 期权链与 Greeks
- 构建铁鹰等价差策略并计算盈亏、盈亏平衡点与保证金
- 分析 OI 支撑阻力、最大痛点与 IV rank 判断期权贵贱
- 粘贴券商持仓 JSON/CSV 计算实时 P&L 与净 Greeks

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3:  NSE's own MCP has no option chain. This one does.
> L39: **Claude Desktop** and any other MCP client: add this to the client's MCP config (for Claude Desktop, *Settings → D
> L84: ### 📊 Option Chain Tools

## 星数曲线

```mermaid
xychart-beta
    title "devag7/Indian-Option-MCP 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 26 --> 36
    line [27, 28, 29, 30, 31, 32, 33, 34, 35, 35]
```

2026-12-04 27 → 2027-01-02 35（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `de27f9301de6` · [字段定义](../../DATASET.md)*
