# awesome-hyperliquid-agents/awesome-hyperliquid-agents

⭐ 34 · Python · CC0-1.0 · 推送 2026-12-19 · [GitHub](https://github.com/awesome-hyperliquid-agents/awesome-hyperliquid-agents) · 组织维护

**AI agent 在 Hyperliquid 上研究、模拟与交易的资源清单**

由 Senpi 维护的策展清单，收录 AI agent 在 Hyperliquid 上可调用的资源：现成 agent、AI 助手连接器与插件、MCP 服务器、技能、模拟器、数据源与 SDK，共 108 条，每周复核。每条记录六个标签：license、needs（所需密钥/账户）、funds（谁能动资金）、simulate（无真金测试方式）、live（能否真实下单）、pay（付费方式）。清单另以 JSON（entries.json）提供给 agent 读取，并给出交给 agent 密钥前的安全清单。条目按字母排序，标注维护者自有条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条目统一记录 license/needs/funds/simulate/live/pay 六个标签
- 同一清单以 entries.json 形式提供给 agent 直接读取
- funds 标签区分 none/you/delegated/custodial 资金控制权
- 提供交给 agent 密钥前的七步安全清单

## 适用场景

- 为 AI 助手挑选可接入 Hyperliquid 的 MCP 服务器或技能
- 评估某个交易 agent 是否触碰资金、能否先用模拟盘测试
- 构建 Hyperliquid 交易 agent 时查找 SDK 与数据源

## 场景标签

`精选清单` `金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: A curated list of what an AI agent can use to research, simulate and trade on Hyperliquid: agents, connectors and pl
> L9: Last reviewed: 2026-12-08. 108 entries. The list is reviewed weekly.
> L15: An entry is here because an agent can call it (an MCP server, a skill, an API, a command line, an SDK or a data fil

## 星数曲线

```mermaid
xychart-beta
    title "awesome-hyperliquid-agents/awesome-hyperliquid-agents 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 3 --> 36
    line [5, 9, 24, 28, 29, 32, 34]
```

2026-12-13 5 → 2026-12-21 34（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bd4c57921cea` · [字段定义](../../DATASET.md)*
