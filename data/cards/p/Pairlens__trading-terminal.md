# Pairlens/trading-terminal

⭐ 30 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Pairlens/trading-terminal) · [官网](https://pairlens.finance) · 组织维护

**本地优先的加密/股票交易终端，内置可操作全终端的 AI 助手**

本地优先的交易终端，支持 14 家加密现货交易所、永续合约、美股（Alpaca）、预测市场（Kalshi/Polymarket）、NFT 与链上 DEX 交易，API 密钥存于系统钥匙串，行情直连交易所。AI 助手提供 113 个工具，可读取行情、控制图表、运行 Python 指标、回测、部署机器人，交易提议需用户显式确认。模型由用户自备（OpenRouter/API key/本地模型），浏览器版无需安装，桌面版为 Tauri 应用，源码以 Bun 构建。App Server 后端未包含在本仓库。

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

- AI 助手带 113 个工具，可跨页面持续对话并驱动终端操作
- API 密钥存于 OS 钥匙串，无中间服务器，支持 PAIRLENS_STANDALONE 离线运行
- 内置 17 个加密场所连接器及美股、预测市场、NFT、DEX 连接器
- 自研 MIT 许可 WebGL2 图表引擎，90 指标、42 绘图工具，支持真实 Python 指标

## 适用场景

- 在单一界面管理多交易所现货、合约与链上 DEX 交易
- 用 AI 助手做带风险护栏的自动化交易与回测
- 编写自定义 Python 指标在本地终端运行
- 搭建私有插件注册表为团队定制连接器与主题

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L20: - **One AI assistant for the whole terminal.** It sits in a dock in the corner, follows you from the chart to the w
> L95: - **AI assistant**: the agentic loop runs entirely client-side in the terminal, mounted above the routed content so
> L152: Pairlens is source-available under the Functional Source License (FSL-1.1-Apache-2.0). In practice:

## 星数曲线

```mermaid
xychart-beta
    title "Pairlens/trading-terminal 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-20"]
    y-axis "stars" 25 --> 31
    line [26, 28, 29, 30, 30]
```

2026-11-21 26 → 2026-12-20 30（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a09f79186888` · [字段定义](../../DATASET.md)*
