# devag7/Indian-Option-MCP

⭐ 33 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/devag7/Indian-Option-MCP) · [官网](https://www.npmjs.com/package/indian-option-mcp) · 个人维护

**印度期权分析的 MCP 服务器：让 AI 助手获取 NSE 期权链与策略工具**

面向 NSE 期货期权的 MCP 服务器，提供 36 个工具：实时期权链、Black-Scholes Greeks 与隐含波动率求解、34 种预设策略构建与收益测算、OI/Max Pain/PCR/GEX 分析、IV rank 与历史波动率对比、仓位与保证金估算等。数据来自 NSE 公开接口与官方 bhavcopy 存档，按四级来源自动降级，在 NSE 屏蔽网络或收盘后仍可返回数据（并标注为日终数据）。通过 npx 或源码构建运行，配置到 Claude Desktop、Cursor 等 MCP 客户端使用；只做分析计算，不下单，无 API key。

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

- 36 个 MCP 工具覆盖期权链、Greeks、IV 分析与风险测算
- 34 种预设策略构建，含收益、盈亏平衡与保证金估算
- 四级数据源自动降级，NSE 屏蔽 IP 或盘后仍可应答
- 无需 API key，npm 包分发，支持源码构建

## 适用场景

- 在 Claude Desktop 里用自然语言查询 NIFTY/BANKNIFTY 期权链
- 构建铁鹰、跨式等组合并计算盈亏与 Greeks
- NSE 接口不可用时从官方 bhavcopy 获取日终链数据
- 读取券商持仓 JSON 做只读的 P&L 与风险分析

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3:  An options desk for NSE F&amp;O inside your AI assistant.
> L12:  36 tools
> L39: **Claude Desktop** and any other MCP client: add this to the client's MCP config (for Claude Desktop, *Settings → D

## 星数曲线

```mermaid
xychart-beta
    title "devag7/Indian-Option-MCP 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 26 --> 33
    line [27, 28, 29, 30, 31, 32, 32]
```

2026-12-03 27 → 2026-12-24 32（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e52c68221b7b` · [字段定义](../../DATASET.md)*
