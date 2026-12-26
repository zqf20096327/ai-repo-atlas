# euriska/opentrader

⭐ 10 · Python · Apache-2.0 · 推送 2026-07-19 · [GitHub](https://github.com/euriska/opentrader) · [官网](https://github.com/euriska/opentrader/releases) · 个人维护

**AI 驱动的算法交易平台：多券商接入、LLM 信号与实时 WebUI**

基于微服务架构（Podman、Redis、TimescaleDB）的算法交易平台：接入 Tradier/Alpaca/Webull 券商（含模拟账户），提供实时 Web 仪表盘、期权与股票持仓监控、策略回测（Backtrader）、期权收益建模与 Greeks 计算。AI 部分包括：经 OpenRouter 调用 LLM 生成交易信号、自然语言交易指令每 5 分钟评估并自动执行、盘后 Claude 交易复盘、带 MCP 工具访问的 AI 聊天代理。安装需 Podman 4.0+ 与 Linux，源码或预构建镜像方式部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多券商接入（Tradier/Alpaca/Webull，模拟+实盘，多账户）
- LLM 信号经 OpenRouter 调用（Claude、GPT-4o 等），按代理可配置模型
- 自然语言 GTC 交易指令由 LLM 定期评估并自动下单
- MCP 代理层：Alpaca/TradingView/Unusual Whales 等 6 个 MCP 服务器

## 适用场景

- 在统一仪表盘管理多个券商账户的股票与期权持仓
- 用自然语言下达交易指令由系统自动执行
- 对期权策略做收益曲线、Greeks 与概率盈利分析
- 回测 EMA 交叉等策略后分配到实盘执行

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: An AI-driven algorithmic trading platform built on a microservices architecture using Podman, Redis, and TimescaleDB
> L18: - **AI-powered signals** — LLM predictor via OpenRouter (Claude, GPT-4o, and more); model assignments configurable 
> L131: |`ot-predictor`|LLM signal scoring + ML ensemble (XGBoost/LightGBM)|—|

## 星数曲线

```mermaid
xychart-beta
    title "euriska/opentrader 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f0cd6517fdc1` · [字段定义](../../DATASET.md)*
