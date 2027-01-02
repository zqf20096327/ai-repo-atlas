# 0xethanq/astra-quant-agent

⭐ 436 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://okx.astraquant.top) · 个人维护 · 中文 README

**自托管 OKX 永续合约交易终端：AI 复盘决策、风险检查与只读仪表盘**

面向 OKX 永续合约的自托管交易系统，由三部分构成：交易模型按计划周期用多周期 K 线、成交量、资金费率等提出等待/开仓/减仓/平仓建议；执行层做入场顺序、止盈止损、杠杆、敞口与日亏损等强制性检查；管理 Agent 用于排查仓位、模型调用、决策与版本差异，但不能直接下单。支持最多 5 个影子策略与主策略并行对比（影子不发真实订单）、策略套件导入回测、固定计划重放。通过 Docker Compose 部署，LLM 凭据可选配置，未配置完整 API 密钥前执行保持 fail-closed。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主策略与最多 5 个影子策略并行对比，影子不发真实订单
- 执行层的 enforced 风险检查（入场顺序/止损止盈/杠杆/敞口/日亏损）
- 管理 Agent 排查未成交订单、拒绝原因与版本差异，不直接下单
- 零 token 预算预检与固定计划重放隔离报价影响

## 适用场景

- 在切换策略前用影子模式观察候选策略对同一行情的响应
- 排查某笔计划未成交是模型等待、执行层拦截还是订单未达交易所
- 自托管部署后通过只读仪表盘复盘 AI 决策与交易台账

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: AstraQuant is a self-hosted system for OKX perpetual futures. A trading model evaluates the portfolio on a schedule,
> L72: |Trading model|Uses closed candles across timeframes, volume, funding and positions to propose waiting, opening, re
> L141: |LLM credentials|OpenAI-compatible `LLM_API_KEY` (wizard presets: DeepSeek / OpenRouter / OpenAI / SiliconFlow / C

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 430 --> 439
    line [431, 432, 433, 432, 433, 434, 435, 434, 433, 434, 436, 437, 438, 436, 436]
```

2026-12-04 431 → 2027-01-02 436（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 low · 依据 README sha `f3ded9e945da` · [字段定义](../../DATASET.md)*
