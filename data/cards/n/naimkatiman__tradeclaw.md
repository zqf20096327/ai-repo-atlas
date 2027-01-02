# naimkatiman/tradeclaw

⭐ 47 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/naimkatiman/tradeclaw) · [官网](https://tradeclaw.win) · 个人维护

**自托管交易信号研究终端：公开可查的成本后信号账本**

自托管的 BUY/SELL 信号研究终端，含 Next.js + PostgreSQL 单体仓库、可导出 CSV/JSON 的公开信号账本、预注册研究档案（含被否决策略）。核心组件 signal-audit 可回放任意 Telegram 信号频道或 CSV 调用，按真实价格与建模成本计算发布者视角与跟随者视角的差距，检出缺失止损、事后编辑等；支持以 Claude Code 插件运行并输出 --brief JSON。自有利信号公开记录为成本后平均亏损，不构成盈利声明；执行默认禁用（fail-closed）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- signal-audit 工具按真实价格回放信号频道，区分'发布时'与'跟随者成交'两种口径并计入成本
- 公开信号账本与成本调整后追踪记录（净期望 −0.56R/笔），含 CSV/JSON 导出
- 预注册研究流程：提交—评审—owner 决策—发布，逐级可校验的 manifest/handoff 工具链
- 可选纸面/testnet 执行默认禁用，需通过 90 天成本调整证据门控

## 适用场景

- 付费前审计某个 Telegram 交易信号频道的真实成本后表现
- 自托管一套信号生成、记录与追踪的研究环境
- 以 Claude Code 插件形式让助手代跑信号审计

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: TradeClaw is a self-hostable research terminal for BUY/SELL signals, an inspectable PostgreSQL ledger, and the publ
> L32: It replays every call on real prices and shows the gap channels hide: what the calls look like **as posted**, and w
> L51: `--brief` prints a short JSON answer. Exit codes: `0` audited, `1` bad input or no calls, `2` a source could not be

## 星数曲线

```mermaid
xychart-beta
    title "naimkatiman/tradeclaw 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-20", "2026-12-31", "2027-01-02"]
    y-axis "stars" 43 --> 48
    line [44, 45, 46, 47, 47]
```

2026-12-04 44 → 2027-01-02 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `35e6a8727426` · [字段定义](../../DATASET.md)*
