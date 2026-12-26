# krukah/robopoker

⭐ 245 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/krukah/robopoker) · [官网](https://robopoker.io) · 个人维护

**Rust 写成的德州扑克 AI 求解库：抽象、CFR 训练与实时求解**

以 Rust 从零实现的扑克 AI 库，覆盖 No-Limit Hold'em 游戏引擎、手牌评估器、基于 Earth Mover's Distance 的层级 k-means 抽象、通用 MCCFR 训练框架与 Deep CFR 神经网络路径，并在对局时对子博弈进行 re-solve。包含评估工具：对 Slumbot 的实盘对测（86K 手 −13.1 bb/100）、GTO 不变量 litmus 测试套件，以及 10,000 手 Pluribus 牌谱回放。通过 crates.io 发布 14 个 crate，训练复现需 PostgreSQL 与多核资源。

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

- 通用 MCCFR 框架，regret/policy/sampling 可插拔，Kuhn/Leduc/RPS 闭式均衡校验
- 基于 EMD 的层级 k-means 抽象，覆盖 3.1T 同构局面，river→preflop
- Deep CFR：RegretNet/StrategyNet 替代查找表，支持浏览器内训练
- Slumbot 实盘对测与 34 项 GTO litmus 测试套件

## 适用场景

- 求解 No-Limit Hold'em 的策略蓝图并做实时子博弈搜索
- 复现 MCCFR/Deep CFR 训练流程用于博弈论研究
- 解析与回放 Pluribus 牌谱并逐决策评分

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: Superhuman-scale poker AI written from scratch in Rust, seeking functional parity with Pluribus¹ and paying homage t
> L22: |**Generic MCCFR framework**|Pluggable regret/policy/sampling, held to closed-form equilibria on Kuhn, Leduc, RPS|
> L35: An abstraction computed once, a blueprint trained against it — by tables or by networks — and a re-solve at play ti

## 星数曲线

```mermaid
xychart-beta
    title "krukah/robopoker 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 235 --> 246
    line [236, 237, 236, 237, 238, 239, 240, 243, 244, 245]
```

2026-11-27 236 → 2026-12-26 245（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `57664ad66d64` · [字段定义](../../DATASET.md)*
