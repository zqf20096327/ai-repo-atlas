# 0xethanq/astra-quant-agent

⭐ 438 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://okx.astraquant.top) · 个人维护 · 中文 README

**自托管 OKX 永续合约 AI 量化决策与执行终端**

面向 OKX USDT 本位永续合约的自托管算法交易与运营系统，组合确定性 Python 微观结构分析、62 条 fail-closed 风险门控与 V3 多 playbook 路由，并附带可选 LLM 推理。提供只读公开工作台（权益/保证金遥测、K 线叠加、AI 决策时间线与 CoT 审计、交易台账）和带管理控制面的后台（AI 助手只读诊断、Key-Value Diff 提案、策略快照与一键回滚、六页签策略配置、回测工作台与反过拟合评估）。通过 Docker Compose 部署，API key 缺失时执行保持 fail-closed。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 62 条 fail-closed 风险门控与多种风险预设
- AI 助手只读诊断 + Diff 提案、策略快照与一键回滚
- 回测工作台：Deflated Sharpe、CSCV PBO、块自助法 95% CI 等反过拟合评估
- 单交易所隔离版本（OKX V5 / Gate V4 / Binance USDⓈ-M）与共享信号总线

## 适用场景

- 自托管运行 OKX 永续合约的量化策略与风控
- 用 AI 助手检查持仓、决策链路并以 Diff+回滚方式改配置
- 在回测工作台做策略回放与反过拟合评估
- 在 Claude Code/Cursor 等 IDE 中经 TradeSkill 技能查询行情或下单

## 场景标签

`金融量化` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L19: **AstraQuant** is a self-hosted algorithmic trading and operations system built natively for **OKX USDT-Margined Pe
> L21: - **Public Workstation (`/`)**: Real-time equity & margin telemetry, interactive candlestick chart with Entry / SL 
> L95: |LLM credentials|OpenAI-compatible `LLM_API_KEY` (wizard presets: DeepSeek / OpenRouter / OpenAI / SiliconFlow / Cu

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 424 --> 439
    line [425, 426, 427, 429, 430, 431, 432, 433, 432, 433, 434, 435, 434, 433, 434, 436, 437, 438, 438]
```

2026-11-27 425 → 2026-12-26 438（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d3666c4003e0` · [字段定义](../../DATASET.md)*
