# 0xethanq/astra-quant-agent

⭐ 437 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://okx.astraquant.top) · 个人维护 · 中文 README

**自托管 OKX 永续合约 AI 量化决策与执行终端**

面向 OKX V5 USDT 永续合约的自托管算法交易系统，由 FastAPI 后端与 Vue 3 前端组成。核心机制包括确定性微观结构分析、62 道 fail-closed 风控闸门、V3 多 playbook 路由、可选 LLM 推理（Model Council 多席位审议）、Key-Value Diff 提案与一键回滚、回测工作台（Deflated Sharpe、CSCV PBO 等防过拟合评估）及实时 Shadow Runner。提供只读公共看板供零配置浏览，自托管经 Docker Compose 部署，LLM 与交易所凭据可选配置。许可证为 AGPL-3.0 加 Commons Clause，非 OSI 开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 62 道 fail-closed 物理风控闸门与风险预设（conservative/balanced/aggressive）
- AI Assistant 只读诊断 + Key-Value Diff 提案 + 预应用快照与一键回滚
- 回测工作台含 Deflated Sharpe、CSCV PBO、weekly block bootstrap 95% CI
- Model Council 多席位模型审议与自动回退主模型

## 适用场景

- 自托管运行 OKX 永续合约的量化策略回测与实盘执行
- 通过 AI 助手只读检查持仓、风控冲突与决策链路
- 在 Claude Code/Cursor 等 agent 环境配合 TradeSkill 技能查询行情
- 只读浏览公共看板研究策略复盘与回放指标

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: **AstraQuant** is a self-hosted algorithmic trading and operations system built natively for **OKX USDT-Margined Pe
> L37:  - **Strategy Workbench**: New drafts default to `candidate_portfolio_v3`. Upgraded instances retain the `llm_portf
> L95: |LLM credentials|OpenAI-compatible `LLM_API_KEY` (wizard presets: DeepSeek / OpenRouter / OpenAI / SiliconFlow / Cu

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 423 --> 438
    line [424, 425, 426, 427, 429, 430, 431, 432, 433, 432, 433, 434, 435, 434, 433, 434, 436, 437]
```

2026-11-25 424 → 2026-12-24 437（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c97ead66c2d7` · [字段定义](../../DATASET.md)*
