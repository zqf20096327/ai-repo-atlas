# 0xethanq/astra-quant-agent

⭐ 427 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://astraquant.top) · 个人维护 · 中文 README

**自托管 OKX 永续合约的 LLM 多模型量化交易决策与执行系统**

自托管算法交易与运维系统，原生对接 OKX V5 API 的 USDT 本位永续合约。将确定性的 Python 微观结构分析与硬性风控闸门（32 项风险参数）同可配置的多席位 LLM 审议（Macro/Tech/Risk/CIO 模型委员会）结合，提供 Web 工作站（实时K线、AI 决策时间线、CoT 审计、交易台账）与对话式管理控制台（配置 diff 提案、一键回滚）。含 DEMO/LIVE 硬隔离机制，避免模拟账户误发真实订单。以 AGPL-3.0 + Commons Clause 等附加条款授权。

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

- 多席位 LLM 委员会审议，可按席位绑定模型并回退到单一主模型
- 确定性 Python 风控闸门与硬性 DEMO/LIVE 账户隔离
- AI 助手通过只读工具检查持仓、漏斗与日志，配置变更为 diff 提案卡并支持一键回滚
- 交易后自动归因并将经验规则注入后续 prompt

## 适用场景

- 自托管运行 OKX 永续合约的 AI 辅助量化交易
- 审计每笔 AI 交易决策的推理链与风控状态
- 在模拟账户中先验证策略再切换实盘

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: **AstraQuant** is a self-hosted algorithmic trading and operations system built natively for **OKX USDT-Margined Pe
> L62:  - **Model Council**: Enable or bypass multi-seat deliberation (`Macro`, `Tech`, `Risk`, `CIO`) with per-seat model
> L19: - **Public Live Workstation (`/`)**: Real-time OKX equity & margin telemetry, interactive candlestick chart with li

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 17 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 393 --> 430
    line [403, 404, 407, 408, 396, 412, 415, 416, 417, 421, 422, 423, 424, 425, 426, 427, 427]
```

2026-10-29 403 → 2026-12-01 427（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6926a0287645` · [字段定义](../../DATASET.md)*
