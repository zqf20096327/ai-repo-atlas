# guangxiangdebizi/FinanceMCP

⭐ 888 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/guangxiangdebizi/FinanceMCP) · 个人维护 · 中文 README

**给 AI Agent 提供多市场金融数据的 MCP 服务器**

基于 Node.js、Express 与 MCP SDK 构建的金融数据 MCP 服务器，提供 19 个稳定工具，覆盖 A 股、港股、美股、加密资产行情、财报、宏观与财经新闻。核心机制包括：多数据源自动路由与降级（Tushare、Qveris、Twingly、恒生聚源、Binance 及免 Key 公开源）、每次返回标注实际数据来源与路由路径、按请求凭证动态裁剪工具列表、v5.2 起内置 610 个指标与因子定义并支持自写公式与因子检验。支持 stdio 与 Streamable HTTP 两种接入方式；公网托管 Endpoint 当前暂停，需本地运行或自行部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个稳定 MCP Tools，多数据源自动路由与降级，返回标注数据来源与完整路由
- 免 Key 公开数据源（Polymarket、SEC EDGAR、Binance 等）开箱即用
- 内置 610 个指标与因子定义，支持自定义公式、跨标的筛选和因子检验
- 支持 stdio 与 Streamable HTTP 双传输，按请求凭证动态裁剪 tools/list

## 适用场景

- 在 Claude、Cursor 等 MCP 客户端中直接查询 A 股/港股/美股行情与财报
- 智能投研工作流中获取带来源追溯的多市场金融数据
- 用免 Key 公开数据源查询宏观数据、美债利率和加密资产行情
- 量化研究中做指标计算、因子定义检索与因子检验

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7:  为 AI Agent 提供统一、可路由、可追溯的多市场金融数据
> L50: 在 FinNote 的整体架构中，FinanceMCP 作为核心的 **金融数据与 MCP 工具服务层**，基于 Node.js、Express 与 Model Context Protocol（MCP）SDK 构建。目前通过 1
> L58: 因此，FinanceMCP 不仅可以作为独立的金融数据 MCP Server 接入 Claude、Cursor、Codex 等 MCP Client 或 AI Agent，也可以作为 FinNote 等上层 AI 应用的金融数据基

## 星数曲线

```mermaid
xychart-beta
    title "guangxiangdebizi/FinanceMCP 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 874 --> 889
    line [875, 876, 877, 878, 879, 881, 882, 884, 885, 886, 888, 888]
```

2026-12-02 875 → 2026-12-31 888（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `a8680f761fd3` · [字段定义](../../DATASET.md)*
