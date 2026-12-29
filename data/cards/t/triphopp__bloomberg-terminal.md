# triphopp/bloomberg-terminal

⭐ 12 · Python · 推送 2026-12-24 · [GitHub](https://github.com/triphopp/bloomberg-terminal) · 个人维护

**本地自托管个人金融终端，多资产行情与研究一体化**

名为 ceres 的本地金融终端：跨资产市场数据、键盘驱动的图表工作台、债券/信用与尾部风险监控、多账户多币种组合账本（含 Greeks、VaR/CVaR、会计校验）、投资研究工作区（论点/开放问题/跟踪数字/Zettelkasten）。每个视图内置 ASK 聊天面板，调用用户配置的模型 API 配合只读工具，从终端自身实时数据生成回答并附来源。后端为 Python FastAPI 加 Rust 计算内核，SQLite 存储并经云盘文件夹在机器间 op-log 同步。README 明确无认证层，仅限本地或可信网络使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ASK 聊天面板以只读工具从终端自身数据回答问题，默认 DeepSeek
- 多账户多币种组合账本：AVCO 手续、Greeks、VaR/CVaR、XIRR 与会计校验
- MCP server 提供 75 个工具供 Claude Code/Desktop 读写研究数据
- 数据源覆盖 FRED、SEC EDGAR、CFTC、Polymarket、Binance 等

## 适用场景

- 本地集中管理自选行情、宏观日历与新闻流
- 记录投资论点并跟踪其关键数字与证伪线
- 跟踪多账户持仓、损益与风险指标
- 让 AI 助手基于终端实时数据做研究问答

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: ceres is a personal financial terminal for local use: cross-asset market data, a
> L34: ## ASK — chat with the terminal
> L68: |AI|ASK (DeepSeek / OpenAI-compatible providers), Claude API (portfolio AI), MCP server for agents|

## 星数曲线

```mermaid
xychart-beta
    title "triphopp/bloomberg-terminal 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-21 10 → 2026-12-29 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `db5b992d69b9` · [字段定义](../../DATASET.md)*
