# Pairlens/trading-terminal

⭐ 31 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Pairlens/trading-terminal) · [官网](https://pairlens.finance) · 组织维护

**本地优先的多市场 AI 交易终端，密钥留在本机**

基于 Tauri/React 19 的桌面与网页交易终端：聚合 14 家加密现货交易所、永续合约、美股（Alpaca）、预测市场（Kalshi/Polymarket）、NFT 与链上 DEX 交易于同一界面。AI 助手运行在客户端，提供 113 个工具（读取行情、控制图表、Python 指标与回测、部署机器人、工作流与告警），交易提案需用户显式确认，风控在 AI 之下强制执行。自带 MIT 许可的 WebGL2 图表引擎（90 个指标、42 种画图工具），API 密钥存于系统钥匙串或本地加密库，无中间服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 助手带 113 个工具，跨页面持续会话，交易需显式确认
- API 密钥与钱包私钥存于 OS 钥匙串/本地加密库，直连交易所
- 自研 MIT 许可 WebGL2 图表引擎，支持本地 Python 指标与回测
- 连接器、AI 供应商、主题均为插件，带公开 SDK 与自托管注册表

## 适用场景

- 在单一界面管理加密、美股、预测市场等多类资产交易
- 通过 AI 助手研究行情、编写指标并回测后部署交易机器人
- 本地优先部署，密钥不出本机的私人交易工作台

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L25: - **One AI assistant for the whole terminal.** It sits in a dock in the corner, follows you from the chart to the w
> L5: The kind of trading desk that usually costs thousands of dollars a year: free, private, and entirely yours. 14 crypt

## 星数曲线

```mermaid
xychart-beta
    title "Pairlens/trading-terminal 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-22", "2026-12-26"]
    y-axis "stars" 25 --> 32
    line [26, 28, 29, 30, 31, 31]
```

2026-11-27 26 → 2026-12-26 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `39dcb2c612f0` · [字段定义](../../DATASET.md)*
