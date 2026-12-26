# SnowCheetos/AutoMoonBot

⭐ 37 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/SnowCheetos/AutoMoonBot) · 个人维护

**面向量化交易者的异构图+强化学习交易研究代码库**

以时序异构图表示证券世界：公司、证券、发布者、文章与申报文件为节点，真实关系为类型化边；graph 模型读取时点快照，actor-critic 策略产生交易决策。核心为 Rust 实现的双时态图存储（moonrs），通过 maturin 暴露 Python 接口；数据以 Arrow/Parquet 追加式存储，首个 provider 为 SEC EDGAR。内建执行模拟器与 walk-forward 回测框架，以 log-growth、CVaR、drawdown 为指标。声明仅为教育用途、非投资建议，状态为 pre-alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双时态图存储与 point-in-time 快照（按 valid time/known time 消除前视与幸存者偏差）
- Rust 执行模拟器建模佣金、冲击成本、融资、拆股、停牌与退市
- LLM 仅离线用于生成节点特征与关系边，不进入交易循环
- 统一 Strategy 协议与 walk-forward 回测框架，含 check_causal 因果校验

## 适用场景

- 研究基于异构图与强化学习的量化交易策略
- 构建带 known_time/valid_time 语义的时点金融数据管道
- 在包含交易成本与约束的模拟器中做 walk-forward 回测

## 场景标签

`金融量化` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L29: This project represents that world as a **temporal heterogeneous graph**: companies, securities, publishers, articl
> L53: Requires Rust ≥ 1.97 (edition 2024) and Python ≥ 3.14.

## 星数曲线

```mermaid
xychart-beta
    title "SnowCheetos/AutoMoonBot 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 34 --> 38
    line [36, 35, 36, 37, 37]
```

2026-11-27 36 → 2026-12-26 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `55fb4805dacd` · [字段定义](../../DATASET.md)*
