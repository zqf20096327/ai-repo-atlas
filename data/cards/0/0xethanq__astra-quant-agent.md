# 0xethanq/astra-quant-agent

⭐ 434 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://okx.astraquant.top) · 个人维护 · 中文 README

**自托管的 OKX 永续合约多模型量化决策与执行系统**

面向 OKX USDT 本位永续合约的自托管算法交易与运维系统：以确定性 Python 微观结构分析与 62 项硬风控闸门为核心，配合可配置的多席位模型议会（Macro/Tech/Risk/CIO）生成决策，附带实时行情工作台、AI 决策时间线与思维链审计界面。管理端提供只读诊断 AI 助手、配置 Diff 提案与一键回滚、策略版本化回放与影子运行。通过 Docker Compose 部署，支持 DEMO/LIVE 环境硬隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多席位 LLM 议会推理，支持按席位绑定模型与自动回退单模型
- 62 项确定性物理风控闸门与三档风险预设（conservative/balanced/aggressive）
- 策略工作台：版本化草稿、历史回放、抗过拟合评估（Deflated Sharpe、CSCV PBO）
- AI 配置变更以 Diff 提案卡片呈现，附预应用快照与一键回滚

## 适用场景

- 7×24 自托管运行 OKX 永续合约的量化交易与风控
- 在 DEMO 环境先验证策略再切换 LIVE 执行
- 通过对话式 AI 助手排查持仓、风控冲突与决策链路
- 对策略做回放审计与实盘-回放一致性核对

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: **AstraQuant** is a self-hosted algorithmic trading and operations system built natively for **OKX USDT-Margined Pe
> L65:  - **Model Council**: Enable or bypass multi-seat deliberation (`Macro`, `Tech`, `Risk`, `CIO`) with per-seat model

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 421 --> 435
    line [422, 423, 424, 425, 426, 427, 429, 430, 431, 432, 433, 432, 433, 434]
```

2026-11-17 422 → 2026-12-16 434（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `dbaaaf51c37c` · [字段定义](../../DATASET.md)*
