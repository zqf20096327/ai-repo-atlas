# The-Swarm-Corporation/AutoHedge

⭐ 6,827 · Python · MIT · 推送 2026-05-11 · [GitHub](https://github.com/The-Swarm-Corporation/AutoHedge) · [官网](https://swarms.xyz/) · 组织维护

**自主交易的多 agent 对冲基金框架，自动分析并执行交易**

基于多智能体架构的自主对冲基金系统：Director、Quant、Risk Management、Execution 四类专职 agent 依次完成策略生成、技术与统计分析、仓位与风险评估、订单执行，输出 JSON 结构化建议并记录审计日志。当前支持 Solana 上的全自动交易，Coinbase 及其他中心化交易所列于规划中。通过 pip 安装，需配置 Jupiter API 等环境变量，运行一条命令即可启动，设计面向机构级可靠性场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Director/Quant/Risk/Execution 四类专职 agent 流水线
- 内置仓位 sizing 与风险优先的执行前风控
- JSON 结构化输出与可配置的企业级审计日志
- 实时市场数据接入（Jupiter API）

## 适用场景

- 在 Solana 上跑全自动多 agent 交易
- 以模块化框架扩展自定义策略与新增交易场所
- 获取结构化交易建议供下游系统使用

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L5: AutoHedge is an enterprise-grade autonomous agent hedge fund that trades on your behalf. It combines swarm intellige
> L15: - **Multi-Agent Architecture**: Specialized agents for each stage of the trading pipeline

## 星数曲线

```mermaid
xychart-beta
    title "The-Swarm-Corporation/AutoHedge 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6717 --> 6837
    line [6727, 6733, 6739, 6742, 6745, 6750, 6756, 6761, 6766, 6769, 6775, 6781, 6783, 6784, 6791, 6793, 6796, 6800, 6806, 6809, 6812, 6814, 6815, 6819, 6821, 6825, 6827]
```

2026-11-24 6,727 → 2026-12-23 6,827（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `71aa98dead4e` · [字段定义](../../DATASET.md)*
