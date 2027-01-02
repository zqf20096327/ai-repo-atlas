# Pairlens/trading-terminal

⭐ 32 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Pairlens/trading-terminal) · [官网](https://pairlens.finance) · 组织维护

**面向个人交易者的本地优先多市场交易终端，内置可驱动界面的 AI 助手**

以 React 19 SPA 为核心、Tauri 2 为桌面壳的交易终端，覆盖加密现货与永续、美股、预测市场、NFT 与链上代币，支持 OKX/Binance 等 20 家交易所连接器。AI 助手在客户端运行 agentic loop，提供 117 个工具（读市场、控图表、写 Python 指标与回测、部署机器人），交易经确认门控。密钥存于 OS keychain，不经过 Pairlens 服务器；推理由用户自带的 API key、OpenRouter、ChatGPT 订阅或本地模型（Ollama/LM Studio）提供。源码可见，许可为 FSL-1.1-Apache-2.0。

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

- AI 助手 117 个工具，agentic loop 全部在客户端运行
- 20 家加密交易所、永续、美股（Alpaca）、预测市场（Kalshi/Polymarket）连接器
- 支持自带 AI：OpenRouter/API key/ChatGPT 订阅/本地模型（Ollama、LM Studio）
- WebGL2 自研图表引擎，91 个指标、42 种画图工具，可写 Python 指标

## 适用场景

- 在一个窗口交易加密现货、永续和美股
- 让 AI 助手读市场、画图表、回测并部署交易机器人
- 通过插件 SDK 构建自己的交易所或 AI 供应商连接器

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: # Pairlens is a free trading terminal you can talk to
> L5: Crypto, perpetual futures, US stocks, prediction markets, on-chain tokens, memecoins and NFTs in one window, with pr
> L34: - **It runs on the AI you already have.** Sign in with OpenRouter, use your ChatGPT plan in the desktop app, paste 

## 星数曲线

```mermaid
xychart-beta
    title "Pairlens/trading-terminal 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 25 --> 33
    line [26, 28, 29, 30, 31, 32, 32]
```

2026-12-04 26 → 2027-01-02 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5fc271bb12f1` · [字段定义](../../DATASET.md)*
