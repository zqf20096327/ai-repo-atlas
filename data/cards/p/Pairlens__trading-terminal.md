# Pairlens/trading-terminal

⭐ 31 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Pairlens/trading-terminal) · [官网](https://pairlens.finance) · 组织维护

**本地优先的 AI 加持多市场交易终端，密钥不出本机**

基于 Tauri + React 的桌面/网页交易终端，覆盖 14 家现货交易所、永续合约、美股（Alpaca）、预测市场、NFT 与链上 DEX。核心机制是市场数据由连接器插件直连交易所、无中间服务器，API 密钥存于 OS keychain 或浏览器加密本地库。AI 助手以 113 个工具贯穿行情读取、图表控制、Python 指标编写、回测、机器人部署等，交易提案需用户确认且风控限制在 AI 之下强制执行；推理由用户自带（API key、OpenRouter 或本地模型），项目自身不售卖模型。源码以 FSL-1.1-Apache-2.0 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 17 个加密场所连接器内置，插件化架构带公开 SDK 与可自托管 Plugin Registry
- AI 助手 113 个工具，agentic loop 完全在客户端运行
- 自带 MIT 许可的 WebGL2 图表引擎，90 指标、42 绘图工具，支持真实 Python 指标
- PAIRLENS_STANDALONE=1 可完全脱离官方服务器运行

## 适用场景

- 在单一界面同时交易加密现货、合约、美股与预测市场
- 用自带 API key 或本地模型驱动 AI 助手分析行情、回测策略
- 在本地部署交易机器人与自动化工作流并保留风控闸门
- 通过插件 SDK 为团队构建私有交易所连接器或主题

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L20: - **One AI assistant for the whole terminal.** It sits in a dock in the corner, follows you from the chart to the w
> L95: - **AI assistant**: the agentic loop runs entirely client-side in the terminal, mounted above the routed content so
> L22: - **Automation with guardrails.** Deterministic strategy signals, price and indicator alerts, and user-defined work

## 星数曲线

```mermaid
xychart-beta
    title "Pairlens/trading-terminal 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 25 --> 32
    line [26, 28, 29, 30, 31, 31]
```

2026-11-24 26 → 2026-12-23 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cc933866c646` · [字段定义](../../DATASET.md)*
