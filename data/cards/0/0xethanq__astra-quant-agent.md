# 0xethanq/astra-quant-agent

⭐ 437 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://okx.astraquant.top) · 个人维护 · 中文 README

**自托管 OKX 永续合约 AI 量化决策与执行终端**

面向 OKX USDT 本位永续合约的自托管算法交易与运维系统：确定性 Python 微观结构分析、62 个 fail-closed 风控门、V3 多剧本路由与可选 LLM 推理结合，提供只读公开工作站（K线叠加、AI 决策时间线、CoT 审计、净 PnL 账本）与管理控制面（AI 助手只读诊断、KV Diff 提案与一键回滚、6 标签策略配置、模型议会、回测工作台与 Shadow Runner）。单交易所隔离设计，另有 Gate/Binance 版本仓库；部署需 Docker Compose 与主机 Python，LLM 与 OKX 凭据可选配置。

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

- 62 个 fail-closed 风控门与混合订单路由（limit/market/smart）
- AI 助手只读诊断 + KV Diff 提案、预应用快照与一键回滚
- 回测工作台：Deflated Sharpe、CSCV PBO、块 bootstrap、实时 Shadow Runner
- 多席位模型议会 deliberation 与 Zero-LLM 跟随者共享信号总线

## 适用场景

- 自托管运行 OKX 永续合约量化策略与风控
- 回测与复盘策略并做反过拟合评估
- 通过对话式 AI 助手只读诊断仓位、日志与决策链路

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: **AstraQuant** is a self-hosted algorithmic trading and operations system built natively for **OKX USDT-Margined Pe
> L35: 1. **Conversational AI Assistant (`/admin/agent`)**: Inspects live positions, 48-cycle order-funnel drop-offs, risk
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `58751277d83f` · [字段定义](../../DATASET.md)*
