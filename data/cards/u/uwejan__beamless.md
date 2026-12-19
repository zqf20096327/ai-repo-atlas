# uwejan/beamless

⭐ 29 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/uwejan/beamless) · [官网](https://docs.rs/tokio-actors) · 个人维护

**Rust 开发者的 OTP 风格 actor 运行时库**

面向 Rust 开发者的 actor 框架，将监督、生命周期与崩溃语义追溯到 Erlang/OTP 的文档化行为（gen_server、supervisor），并把已知偏离点明确列出。每个 actor 的运行循环是一个独立的 tokio::task，不引入自定义调度器、宏或隐藏魔法。核心机制包括 OneForOne/OneForAll/RestForOne/SimpleOneForOne 重启策略、滑动窗口重启预算与升级、分层终止阶梯、枚举与 kill 接口。库以 crates.io 发布，提供文档与 CI。README 明确声明无分布式层，定位为本地优先。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监督/重启/清理语义逐一对照 OTP 文档并列出已知偏离
- OneForOne、OneForAll、RestForOne、SimpleOneForOne 四种重启策略
- 滑动窗口重启预算耗尽后按 OTP shutdown 语义向上升级
- actor_ids/actor_status/kill_by_id 系统级枚举与终止接口

## 适用场景

- 在 Rust 服务中实现需要监督与自动重启的并发 actor 架构
- 需要 OTP 风格 let-it-crash 故障处理的 Tokio 项目
- 构建本地优先的消息传递/Agent 类并发系统

## 场景标签

 · 领域:系统编程/并发框架

## 证据(README 行号)

> L9: **An OTP-style actor runtime for Rust: supervision, lifecycle and crash semantics traced to Erlang/OTP, with the kno
> L11: Beamless is an actor framework for Rust developers who want Erlang/OTP-style failure handling without the ceremony.

## 星数曲线

```mermaid
xychart-beta
    title "uwejan/beamless 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 28 --> 31
    line [30, 29, 29]
```

2026-12-10 30 → 2026-12-19 29（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `2edfb2166e5b` · [字段定义](../../DATASET.md)*
