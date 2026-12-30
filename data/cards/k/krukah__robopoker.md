# krukah/robopoker

⭐ 247 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/krukah/robopoker) · [官网](https://robopoker.io) · 个人维护

**给研究/工程人员的 Rust 无限制德州扑克 AI 求解库**

以 Rust 编写的扑克 AI 库，覆盖从牌力评估、同构抽象（层次 k-means + Earth Mover's Distance）、MCCFR 蓝图训练、Deep CFR 神经网络版本，到实时子博弈重解的完整流程。提供 crates.io 发布的多个 crate 与内部 crate（训练编排、HTTP/WebSocket 后端、认证、Slumbot 基准客户端等）。训练资源为 16 vCPU/120 GB，PostgreSQL 14+ 用于持久化与编排；通过 cargo 运行 trainer 等二进制复现。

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

-  MCCFR 通用框架：可插拔 regret/policy/sampling，含表格与 Deep CFR 两种训练路径
- 层次 k-means 抽象：3.1 万亿同构局面按 Earth Mover's Distance 逐街聚类
- 实时搜索：depth-limited 与 safe multi-world 子博弈重解
- 基准评估：对 Slumbot 实时对局 86K 手，−13.1 bb/100；34/6 litmus 测试套件

## 适用场景

- 研究不完全信息博弈的 CFR 求解与抽象方法
- 回放并逐决策评分 Pluribus 已公开的 1 万手牌
- 在浏览器中通过 WebAssembly 可视化 Kuhn/RPS 的 Deep CFR 训练

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: Superhuman-scale poker AI written from scratch in Rust, seeking functional parity with Pluribus¹ and paying homage t
> L22: |**Generic MCCFR framework**|Pluggable regret/policy/sampling, held to closed-form equilibria on Kuhn, Leduc, RPS|
> L54: - `mccfr` — game-agnostic `Encoding` → `Solver` → `Tree`, external sampling, dynamic tree construction

## 星数曲线

```mermaid
xychart-beta
    title "krukah/robopoker 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30"]
    y-axis "stars" 235 --> 248
    line [237, 236, 237, 238, 239, 240, 243, 244, 245, 247]
```

2026-12-01 237 → 2026-12-30 247（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `24a2dcbf267b` · [字段定义](../../DATASET.md)*
