# swcstudiospace/PumpDesk

⭐ 364 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/swcstudiospace/PumpDesk) · 组织维护

**面向交易者的 AI 多智能体加密货币与 memecoin 风控交易台**

PumpDesk 是由十个专职 agent 席位（CHIEF、RISK、SCOUT 等）协作运行的加密货币交易台：每笔交易经侦察、风控否决、入场/出场与记录，决策对照已记录证据与硬性亏损限制定价。策略按 BACKTEST→PAPER→LIVE_ELIGIBLE 阶段依据分级证据晋升，实盘路径被九项前置条件的 live gate 锁定，当前版本下退出码 3 保持关闭。以 Python CLI（uv）与 agent 插件清单形式提供，支持多种 agent 宿主加载指令树；明确声明不提供收益承诺，实盘需人工创建带名义上限的 arm 记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 十个专职 agent 席位分工执行侦察、风控否决与交易记录
- 策略依分级证据从回测到模拟盘逐级晋升，不可跳级
- 实盘路径受九项前置条件 gate 约束，当前版本默认关闭
- RISK 席位持绝对否决权，交易需人工按工单 ID 批准

## 适用场景

- 在模拟盘上检验自己的交易策略再决定是否实盘
- 以自然语言让已有 agent 宿主代为运行交易台
- 按精算/风控视角审查模型的数据、验证与亏损限制

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L14: PumpDesk is a self-learning, self-improving trading desk for Solana memecoins and crypto, run by AI agents. Ten spe
> L34: - **Real money only through the live gate.** The live path is built (a gate-first live adapter and a segregated sig
> L125: - Ten specialist seats: CHIEF, SCOUT, RISK, WHALE, SNIPER, RUG, EXIT, SHILL, SIGNAL, JOURNAL (`agents/`)

## 星数曲线

```mermaid
xychart-beta
    title "swcstudiospace/PumpDesk 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 282 --> 371
    line [289, 316, 324, 333, 336, 344, 345, 355, 364]
```

2026-12-21 289 → 2026-12-31 364（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `445ba37a4cb6` · [字段定义](../../DATASET.md)*
