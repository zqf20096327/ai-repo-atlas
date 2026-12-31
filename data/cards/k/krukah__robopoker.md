# krukah/robopoker

⭐ 247 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/krukah/robopoker) · [官网](https://robopoker.io) · 个人维护

**Rust 编写的德州扑克 AI 求解器库：抽象、训练与实时搜索**

用 Rust 从零实现的超人尺度扑克 AI 库，目标是与 Pluribus 等系统功能对等。关键机制分三步：基于同构局面与 Earth Mover's Distance 的层次 k-means 抽象；可插拔采样/遗憾/策略的 MCCFR 框架训练蓝图（表格或 Deep CFR 网络）；对局时深度受限的子博弈重解。附 Slumbot 实测（−13.1 bb/100）与 litmus 策略校验套件。多数复现路径需 PostgreSQL 存储抽象与检查点，训练资源为 16 vCPU / 120 GB。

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

- 纳秒级手牌评估器与精确结算的无限注德州引擎
- 游戏无关的 MCCFR 框架，遗憾/策略/采样可插拔
- 实时子博弈重解、局部最佳响应与动作翻译
- Deep CFR 网络版可在浏览器中编译运行（WebAssembly）

## 适用场景

- 研究不完全信息博弈的 CFR 求解与抽象方法
- 复现从聚类抽象到蓝图训练再到实时搜索的完整流程
- 用 litmus 套件在数秒内校验策略是否违背 GTO 不变量
- 回放并逐决策评分 Pluribus 公开牌局历史

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: Superhuman-scale poker AI written from scratch in Rust, seeking functional parity with Pluribus¹ and paying homage t
> L22: |**Generic MCCFR framework**|Pluggable regret/policy/sampling, held to closed-form equilibria on Kuhn, Leduc, RPS|
> L37: An abstraction computed once, a blueprint trained against it — by tables or by networks — and a re-solve at play ti

## 星数曲线

```mermaid
xychart-beta
    title "krukah/robopoker 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 235 --> 248
    line [237, 236, 237, 238, 239, 240, 243, 244, 245, 247, 247]
```

2026-12-02 237 → 2026-12-31 247（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `dd40c9d7bb10` · [字段定义](../../DATASET.md)*
