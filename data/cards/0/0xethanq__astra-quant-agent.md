# 0xethanq/astra-quant-agent

⭐ 426 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://astraquant.top) · 个人维护 · 中文 README

**自托管 OKX 永续合约的 AI 量化决策与执行系统**

面向 OKX USDT 本位永续合约（V5 API）的自托管算法交易系统：以确定性 Python 微观结构分析与硬性风控闸门（32 项参数）为核心，叠加可配置的多席位 LLM 议会（Macro/Tech/Risk/CIO）决策。提供实时行情与持仓遥测的公共 Web 工作台、带配置 diff 提案与一键回滚的 AI 助手控制台、交易台账与策略复盘。Docker Compose 部署，DEMO/LIVE 密钥隔离防止误下真实订单。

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

- 多席位 LLM 议会决策，支持逐席位模型绑定与回退单一主模型
- 确定性 Python 风控闸门（32 项参数）与 DEMO/LIVE 硬隔离
- 配置变更以 diff 提案卡呈现，带策略快照与一键回滚
- 交易后自动归因复盘，经验规则可回注后续提示词

## 适用场景

- 自托管运行 OKX 永续合约的模拟与实盘量化交易
- 通过 AI 助手检查持仓、风险冲突与运行日志
- 对策略配置做带快照与回滚的受控修改

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: **AstraQuant** is a self-hosted algorithmic trading and operations system built natively for **OKX USDT-Margined Pe
> L62:  - **Model Council**: Enable or bypass multi-seat deliberation (`Macro`, `Tech`, `Risk`, `CIO`) with per-seat model

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 18 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 393 --> 429
    line [401, 402, 403, 404, 407, 408, 396, 412, 415, 416, 417, 421, 422, 423, 424, 425, 426, 426]
```

2026-10-27 401 → 2026-11-29 426（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3fc5dfe916c4` · [字段定义](../../DATASET.md)*
