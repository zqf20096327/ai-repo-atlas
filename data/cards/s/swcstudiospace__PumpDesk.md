# swcstudiospace/PumpDesk

⭐ 368 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/swcstudiospace/PumpDesk) · 组织维护

**面向交易者的 AI 多智能体加密货币对冲交易台**

以 AI 智能体团队运营的 Solana memecoin 与加密货币交易台：十个专职席位（CHIEF/RISK/SNIPER 等）负责侦察、定仓、否决、进出场与交易记录。核心机制是分阶段晋级——策略仅在可回放、分级评定的证据上从回测晋级到纸面交易再到实盘资格，实盘被九项前置条件的闸门锁住（当前版本强制关闭），纸面优先、人工按票据 ID 审批、私钥永不采集。面向交易者而非程序员，可经 Claude Code、Cursor、Muse 等 agent 宿主加载运行。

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

- 十个专职智能体席位分工完成侦察、定仓、否决、进出场与交易记录
- 策略按分级证据从 BACKTEST→PAPER→LIVE_ELIGIBLE 分阶段晋级，不跳级
- 实盘闸门强制关闭：九项前置条件未满足时 --mode live 以退出码 3 拒绝
- 为 Grok Bot/Claude Code/Cursor/Grok Build/Muse/Dot 提供插件清单或适配器

## 适用场景

- 在纸面模式验证自己的 memecoin 交易策略后再考虑实盘
- 通过对话式 agent 宿主驱动交易台而无需命令行操作
- 以精算视角评估模型数据质量、损失限额与验证流程

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L14: PumpDesk is a self-learning, self-improving trading desk for Solana memecoins and crypto, run by AI agents. Ten spe
> L125: - Ten specialist seats: CHIEF, SCOUT, RISK, WHALE, SNIPER, RUG, EXIT, SHILL, SIGNAL, JOURNAL (`agents/`)
> L134: The desk starts in **research** mode. **paper** is the simulated-fill level: `pumpgrok run --mode paper --once --r

## 星数曲线

```mermaid
xychart-beta
    title "swcstudiospace/PumpDesk 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 282 --> 373
    line [289, 316, 324, 333, 336, 344, 345, 355, 364, 366, 366]
```

2026-12-21 289 → 2027-01-02 366（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `367e3ab1dd9b` · [字段定义](../../DATASET.md)*
