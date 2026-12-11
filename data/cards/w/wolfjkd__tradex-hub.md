# wolfjkd/tradex-hub

⭐ 78 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/wolfjkd/tradex-hub) · 个人维护 · 中文 README

**为 AI Agent 提供本地 A 股数据统一接入的 MCP/REST 金融数据中台**

本地运行的金融数据中台，把通达信、腾讯财经、东方财富、同花顺、新浪、巨潮等 80+ 上游数据源统一封装为 202 个 MCP 工具与 90 个 REST 端点，供 AI Agent 与前端看板调用。SmartRouter 按封禁风险分梯队路由，自动健康检查、故障隔离与降级；附带技术指标计算、交易信号生成、Prometheus 监控、SQLite 写操作持久化与 TypeScript/Python 双 SDK。需 Python 3.13+，仅本地部署，不含云服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 202 个 MCP 工具 + 90 个 REST 端点，双协议共享同一业务逻辑层
- SmartRouter 按封禁风险三梯队自动选择数据源并自动降级
- 内置 MACD/KDJ/RSI/BOLL 指标计算、条件选股、交易信号生成
- Prometheus 指标、监控看板、访问日志双写与三层令牌桶限流

## 适用场景

- 让 Claude Code、Cursor 等 AI Agent 直接调用 A 股行情与财务数据
- 量化研究/短线复盘时获取多源股票数据与涨停信息
- 为前端看板或自定义脚本提供统一 REST 数据接口

## 场景标签

`金融量化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L17: tradex-hub 是一个**本地运行的金融数据中台**，把分散在多个数据源（通达信、腾讯财经、东方财富、同花顺、新浪、巨潮、财联社、AKShare 等）的 A 股数据，统一封装成 **202 个 MCP 工具** + **90
> L58: |**MCP**|AI Agent 对话式调用（工具描述可被 LLM 理解）|JSON-RPC over HTTP，202 个工具|
> L19: **核心定位**：让 AI Agent **不用关心数据从哪儿来、怎么反爬、怎么降级** —— 只管调一个统一接口，tradex-hub 自动选最优数据源、自动健康检查、自动故障隔离。

## 星数曲线

```mermaid
xychart-beta
    title "wolfjkd/tradex-hub 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-11"]
    y-axis "stars" 71 --> 79
    line [72, 73, 74, 75, 76, 77, 78, 78]
```

2026-11-12 72 → 2026-12-11 78（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `582b57d0691e` · [字段定义](../../DATASET.md)*
