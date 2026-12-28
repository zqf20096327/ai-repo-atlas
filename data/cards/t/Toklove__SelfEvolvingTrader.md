# Toklove/SelfEvolvingTrader

⭐ 16 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Toklove/SelfEvolvingTrader) · [官网](https://toklove.github.io/SelfEvolvingTrader/) · 个人维护

**LLM 决策的价格行为自进化交易框架，支持币安合约执行**

基于 Al Brooks 价格行为方法与市场微观结构的加密货币交易分析执行框架：LLM 作为决策引擎，结合五周期状态识别、L2 订单簿指标（OBI/OFI/CVD）、反事实归因（delta_R）与正负经验卡片检索实现自进化。默认 paper 模式，接入 Binance Testnet/Live 需显式确认短语，附带每日亏损熔断与 Kill Switch。提供 Web 仪表盘（最多 12 市场监控、SSE 流式推理）、CLI 批量回测训练、多渠道告警。Python 3.10+ 运行，兼容任意 OpenAI 兼容端点。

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

- LLM 决策引擎配合反事实归因与经验卡片检索的上下文进化机制
- 默认 paper 模式，Live 需输入 ENABLE_LIVE_TRADING 确认并带熔断/Kill Switch
- Prompt 前缀缓存布局与每日 token/USD 预算熔断控制成本
- 支持最多 12 个市场并发监控与 Binance USDT-M Testnet/Live 执行

## 适用场景

- 在 Binance Testnet 验证价格行为策略后再评估实盘
- 用历史 K 线批量回测训练正负经验卡片
- 多市场并发监控并推送飞书/Telegram/Discord 告警

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **An AI Trading Analysis & Execution Framework Powered by Al Brooks Price Action × Market Microstructure × Counterfa
> L91: Works with any OpenAI-compatible provider (OpenAI, DeepSeek, OpenRouter, Gemini, local Ollama, vLLM, etc.):

## 星数曲线

```mermaid
xychart-beta
    title "Toklove/SelfEvolvingTrader 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 5 --> 17
    line [6, 9, 12, 16]
```

2026-12-25 6 → 2026-12-28 16（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `678bed610eed` · [字段定义](../../DATASET.md)*
