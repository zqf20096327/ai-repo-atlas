# vico6885/TrueRise

⭐ 7 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/vico6885/TrueRise) · 个人维护 · 中文 README

**为 Agent 评估声明提供可离线复算证书的诚信审计层**

面向 agent 评估声明（如“性能提升 X%”）的完整性层：提供反作弊基准，使隐藏分母的 best-of-N、事后修改阈值、自报证据等作弊方式按机制失败；生成的声明证书可由第三方离线字节级复算，篡改即失败闭合。附因果完整性引擎对声明类型分级，并以 Rust 运行时实现受治理的 RSI 生成循环（提案→人工批准→应用→再评估→回滚）。README 自述尚无外部采用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 声明证书支持第三方离线字节级复算，篡改失败闭合
- 机制化拦截隐藏分母 best-of-N、事后阈值、自报证据等作弊族
- 因果完整性引擎：假设账本、反驳器组、幸运通过检测
- Apache-2.0/MIT 双许可，Python SDK 与 13 个 Rust crate

## 适用场景

- 评估工程师对任意 solver 运行反作弊基准
- agent/harness 作者为改进声明附加可复算证书
- 合规/审计场景离线核验评估结果
- RSI 研究参考受治理的 gen0→gen1 循环实现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L42: **Who it is for / at a glance**: evaluation engineers (run the bench against
> L48: In search terms: this is an **agent evaluation integrity layer** — sealed
> L55: **Where it fits across the agent stack**: TrueRise audits the *claims* that

## 星数曲线

```mermaid
xychart-beta
    title "vico6885/TrueRise 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-18", "2026-12-22"]
    y-axis "stars" 2 --> 8
    line [3, 4, 7, 7]
```

2026-12-09 3 → 2026-12-22 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ea5fb603398f` · [字段定义](../../DATASET.md)*
