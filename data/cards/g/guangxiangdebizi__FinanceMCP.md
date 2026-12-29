# guangxiangdebizi/FinanceMCP

⭐ 886 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/guangxiangdebizi/FinanceMCP) · 个人维护 · 中文 README

**为 AI Agent 提供多市场金融数据的 MCP 服务器**

基于 Node.js 与 MCP SDK 构建的金融数据工具服务，通过 19 个稳定 MCP 工具向 AI Agent 提供 A 股、港股、美股、加密资产的行情、财报、宏观与财经新闻数据。核心机制是多数据源智能路由与自动降级（Tushare、Qveris、Twingly、恒生聚源、Binance 及多个免 Key 公开源），每次返回标注实际数据来源与路由路径。支持 stdio 与 Streamable HTTP 双接入；部分数据源需 Token，Binance 等公开数据免 Key。v5 起内置 610 个指标与因子定义，支持自写公式与因子检验。公网托管服务当前暂停，仅本地 stdio 或自行部署。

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

- 19 个稳定 MCP 工具，覆盖多市场行情、财报、宏观与新闻
- 多数据源自动路由与降级，返回标注来源与完整路由
- v5.2 起内置 610 个指标与因子定义，支持自定义公式与因子检验
- 支持 stdio 与 Streamable HTTP 双传输模式

## 适用场景

- 让 Claude/Cursor 等 MCP 客户端直接查询 A 股、港股、美股行情与财报
- 在 AI 投研工作流中按来源追溯金融数据
- 用免 Key 公开数据源查询加密行情与宏观指标
- 检索并调用 610 个指标因子定义做筛选与检验

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L48: 在 FinNote 的整体架构中，FinanceMCP 作为核心的 **金融数据与 MCP 工具服务层**，基于 Node.js、Express 与 Model Context Protocol（MCP）SDK 构建。目前通过 1
> L7:  为 AI Agent 提供统一、可路由、可追溯的多市场金融数据
> L63: |🧭|**智能路由**|同时支持 Tushare、Qveris、Twingly、恒生聚源、Binance 与公开数据源|

## 星数曲线

```mermaid
xychart-beta
    title "guangxiangdebizi/FinanceMCP 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-29"]
    y-axis "stars" 874 --> 887
    line [875, 876, 877, 878, 879, 881, 882, 884, 885, 886, 886]
```

2026-11-30 875 → 2026-12-29 886（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `c26966226f79` · [字段定义](../../DATASET.md)*
