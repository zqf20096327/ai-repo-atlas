# swcstudiospace/PumpDesk

⭐ 336 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/swcstudiospace/PumpDesk) · 组织维护

**给交易者的 Solana memecoin 多 agent 精算对冲交易台**

一个由 AI agent 驱动的 Solana memecoin 与加密货币交易台：十个专职席位（CHIEF/SCOUT/RISK 等）分工侦察、风控、进场、离场与记录，按精算方式对每个决策计价。核心机制是分级晋升——策略只能凭回测到模拟盘的可复现证据逐步晋升，实盘被九项前置条件的 live gate 锁定，本版本中该 gate 强制关闭（--mode live 以退出码 3 拒绝）。面向交易者而非程序员，可让已有 agent 宿主代为部署与驱动。许可证 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 十个专职席位的多 agent 交易台与 35 个 SKILL.md 流程
- BACKTEST→PAPER→LIVE_ELIGIBLE 的证据分级晋升机制与参数自动调优回滚
- 九项前置条件的 live gate，本版本强制保持实盘关闭
- 提供 Grok Bot/Claude Code/Cursor/Grok Build/Muse/Dot 六种宿主的加载清单

## 适用场景

- 在模拟盘上验证自己的 memecoin 策略后再决定是否实盘
- 通过对话式 agent 宿主驱动交易台而不用命令行
- 以精算视角审计策略的数据质量、风控与损失上限

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L12: PumpDesk is a self-learning, self-improving trading desk for Solana memecoins and crypto, run by AI agents. Ten spe
> L14: It is built for traders, not only for programmers. You don't need to drive a command line: ask the agent you alread

## 星数曲线

```mermaid
xychart-beta
    title "swcstudiospace/PumpDesk 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 285 --> 340
    line [289, 316, 324, 333, 336]
```

2026-12-21 289 → 2026-12-26 336（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9cd7f7077d0a` · [字段定义](../../DATASET.md)*
