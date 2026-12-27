# 0xethanq/astra-quant-agent

⭐ 438 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://okx.astraquant.top) · 个人维护 · 中文 README

**面向 OKX 永续合约交易者的自托管量化交易终端**

自托管的 OKX 永续合约交易终端，覆盖信号生成、AI 复核（批准/降险/否决）、62 项风险闸门、订单路由与执行、复盘回测及只读实时看板。核心含对话式 Agent 控制台（只读工具+KV Diff 提案与一键回滚）、8 页签策略配置（抗过拟合评估、Shadow Runner、Model Council 多席位审议）、事后归因与经验规则。提供只读公共看板与 Docker Compose 自部署两条路径，API key 未配置时执行保持 fail-closed。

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

- AI 复核信号：批准/降险/否决，审批后仍有过期K线与报价偏移取消机制
- 对话式 Agent 控制台：只读工具检视持仓/漏斗/日志，配置变更为 Diff 提案+快照回滚
- Model Council 多席位审议（Macro/Tech/Risk/CIO），逐席位绑定模型并可回退
- 抗过拟合评估：Deflated Sharpe、CSCV PBO、块 bootstrap、实时 Shadow Runner

## 适用场景

- 自托管运行 OKX 永续量化策略并全程只读审计
- 查看从信号产生到成交的完整决策链与拒绝原因
- 多交易所版本共享信号，跟随端零 LLM 开销

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: A self-hosted terminal for OKX perpetuals. Define the setup and risk limits, let AI review candidates, and inspect w
> L38: 1. **Conversational AI Assistant (`/admin/agent`)**: Inspects live positions, 48-cycle order-funnel drop-offs, risk
> L23: Take **VWAP reclaim**. The 4h trend sets the direction. A 15m close back across the volume-weighted average on elev

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 425 --> 439
    line [426, 427, 429, 430, 431, 432, 433, 432, 433, 434, 435, 434, 433, 434, 436, 437, 438, 438]
```

2026-11-28 426 → 2026-12-27 438（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `b8a3a2a196f0` · [字段定义](../../DATASET.md)*
