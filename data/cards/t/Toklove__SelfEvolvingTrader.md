# Toklove/SelfEvolvingTrader

⭐ 23 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Toklove/SelfEvolvingTrader) · [官网](https://toklove.github.io/SelfEvolvingTrader/) · 个人维护 · 中文 README

**AI 价格行为交易终端：LLM 经验卡进化驱动加密合约分析执行**

基于 Al Brooks 价格行为方法的加密货币期货交易分析框架：LLM 逐 bar 生成决策，反事实归因（delta_R）评估每步动作，经验卡按市场状态检索并由 LLM 策展实现上下文进化；默认 paper 模式，实盘需输入确认短语并受每日亏损熔断、一键 Kill Switch 等风控约束。提供 Web 终端、回测批量训练 CLI、可插拔策略包（含缠论/ICT/Wyckoff）、MCP Server 与多交易所适配器，支持 Docker 部署，界面中英双语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 反事实归因（delta_R）+ 经验卡相似度检索的上下文进化机制
- 四种可插拔策略包：al-brooks-pa/ict-smc/wyckoff/缠论
- 内置 Binance Testnet/Live 执行器，适配 OKX/Bybit/Hyperliquid
- MCP Server 暴露状态分类与经验卡检索给 Claude Desktop 等

## 适用场景

- 离线 demo 下零配置体验 AI 交易终端
- 在 Binance Testnet 验证价格行为策略后再评估实盘
- 通过回测批量训练和多线程并行生成经验卡
- 经 MCP Server 让 Claude Desktop 调用状态分类与报告

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **An AI Trading Analysis & Execution Framework Powered by Al Brooks Price Action × Market Microstructure × Counterfa
> L63: - **Scale-Free Similarity Retrieval & AI Card Curation**: Retrieves positive and negative experience cards ranked b

## 星数曲线

```mermaid
xychart-beta
    title "Toklove/SelfEvolvingTrader 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 23
    line [6, 9, 12, 16, 19, 20, 22, 22]
```

2026-12-25 6 → 2027-01-02 22（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `61159ce28b45` · [字段定义](../../DATASET.md)*
