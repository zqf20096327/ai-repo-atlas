# uwejan/beamless

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/uwejan/beamless) · [官网](https://docs.rs/beamless) · 个人维护

**给 Rust 开发者的 OTP 式 actor 运行时：监督与崩溃语义对齐 Erlang/OTP**

面向 Rust 开发者的 actor 框架：每个 actor 的运行循环是一个独立的 tokio::task，无自定义调度器、无宏。核心机制是故障语义：panic 捕获、子进程死亡通知（ChildEvent）、OneForOne/OneForAll/RestForOne/SimpleOneForOne 自动重启、滑动窗口重启预算耗尽后升级、有界的强制终止阶梯，行为逐条对照 Erlang/OTP 的 gen_server 与 supervisor 文档，并列出已知偏离。README 声明无分布式层，定位为本地优先。限制包括 panic="abort" 构建下无进程内监督、共享单进程单堆、无每 actor 内存上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监督/重启/终止语义逐条对照 OTP gen_server 与 supervisor 文档，偏离项明确列出
- 每条故障保证均有测试套件覆盖
- actor 即 tokio::task，无自定义调度器与宏
- 提供 actor_ids/actor_status/kill_by_id 的系统级枚举与终止能力

## 适用场景

- 在 Rust 服务中实现带监督树的并发 actor 架构
- 需要文档化崩溃恢复语义的后台任务编排
- 从 Erlang/OTP 背景迁移故障处理模型到 Rust

## 场景标签

 · 领域:开发框架/并发运行时

## 证据(README 行号)

> L9: **An OTP-style actor runtime for Rust: supervision, lifecycle and crash semantics traced to Erlang/OTP, with the kno
> L11: Beamless is an actor framework for Rust developers who want Erlang/OTP-style failure handling without the ceremony.

## 星数曲线

```mermaid
xychart-beta
    title "uwejan/beamless 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 27 --> 31
    line [30, 29, 28, 28]
```

2026-12-10 30 → 2027-01-02 28（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `777c86d4003d` · [字段定义](../../DATASET.md)*
