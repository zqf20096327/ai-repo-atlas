# Pairlens/trading-terminal

⭐ 32 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Pairlens/trading-terminal) · [官网](https://pairlens.finance) · 组织维护

**可对话的本地优先交易终端：加密/股票/NFT 一窗交易**

基于 Tauri 2 与 React 19 的开源交易终端，覆盖现货、永续合约、美股、预测市场、NFT 与链上代币，内置 19 个交易所连接器与自研 WebGL2 图表引擎（91 指标、42 画图工具）。AI 助手在客户端本地运行 agentic loop，带 117 个工具可读取行情、绘图、写 Python 指标、回测并部署机器人，交易提案需用户确认且风控在 AI 之下执行。API 密钥存于系统钥匙串，数据直连交易所；支持浏览器、桌面安装包与源码三种运行方式，无需账户。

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

- AI 助手 117 个工具：行情读取、绘图、Python 指标、回测、机器人与告警部署
- 19 个加密交易所连接器与自研 WebGL2 图表引擎，MIT 许可独立仓库
- 密钥存于 OS keychain，行情与订单直连交易所，无中间服务器
- 插件 SDK 与可自托管的插件注册表，AI 提供商/交易所/主题均为插件

## 适用场景

- 在一个窗口里同时盯加密、美股与 NFT 行情并下单
- 用自然语言让 AI 助手画指标、回测策略、部署交易机器人
- 本地优先运行，密钥不出机器地连接交易所 API

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: # Pairlens is a free trading terminal you can talk to
> L31: - **One assistant for the whole terminal.** It opens from one button on every page, sees what you are looking at, a
> L105: - **AI assistant**: the agentic loop runs entirely client-side in the terminal, mounted above the routed content s

## 星数曲线

```mermaid
xychart-beta
    title "Pairlens/trading-terminal 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 33
    line [26, 28, 29, 30, 31, 32, 32]
```

2026-12-03 26 → 2027-01-01 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `eb3e9d6fd828` · [字段定义](../../DATASET.md)*
