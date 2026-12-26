# Julian-dev28/pathiel

⭐ 36 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Julian-dev28/pathiel) · [官网](https://julian-dev28.github.io/pathiel/) · 个人维护

**面向交易者的 Hyperliquid 永续合约 AI 交易代理（MCP 服务器/Claude 插件）**

开源 Hyperliquid MCP 服务器与 Claude Code 插件，提供 30 个工具：读取永续合约市场数据、订单簿、资金费率与账户仓位，并以括号单（入场、止损、止盈一次下单）方式下单。默认风险参数为 3 倍杠杆、单笔 1% 权益。研究功能无需账户与密钥；交易需 Hyperliquid API 钱包，主钱包密钥不进入程序且无法提币。支持 testnet 模式、dry-run、每次实盘下单前需确认，无后台调度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 个 MCP 工具覆盖行情读取、账户查询、风险仓位与括号单下单
- 每单强制附带止损与止盈，拒绝低于 2R 的括号单
- 无密钥时只读；API 钱包密钥可交易、不可提币
- 提供原油、贵金属、标普 500、HYPE 桌面简报（desk briefs）

## 适用场景

- 在 Claude Code 中读取 BTC/黄金等永续合约行情与资金费率
- 通过自然语言让代理按固定风险参数执行括号单
- 在 testnet 上用测试资金练习交易流程
- 获取原油/金属桌面简报作为研究起点

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L21: pathiel is a free, open-source Hyperliquid MCP server and Claude Code plugin: 30 tools that read Hyperliquid perpet
> L22: It works out of the box for research with no account and no key; add a Hyperliquid API wallet and every trade is on

## 星数曲线

```mermaid
xychart-beta
    title "Julian-dev28/pathiel 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-27 36 → 2026-12-26 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `ac91f3709f4e` · [字段定义](../../DATASET.md)*
