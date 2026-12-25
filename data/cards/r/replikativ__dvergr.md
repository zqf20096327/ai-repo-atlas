# replikativ/dvergr

⭐ 41 · Clojure · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/replikativ/dvergr) · [官网](https://simm.is) · 个人维护

**面向开发者的 Clojure LLM agent 框架，带类 git 记忆模型**

dvergr 是一个 Clojure 库与开发者守护进程：以基于消息的 room 机制协调多个参与者（Clojure 函数、人或模型），内置 agent harness 运行模型与工具循环、管理上下文与 token 预算，并通过 SCI 沙箱让 agent 执行 Clojure 代码；状态存储基于 Datahike，支持 fork/分支以试用并评估候选程序。自身无界面，通过 REPL、MCP 或 Telegram 驱动。运行需 JDK 22+ 与 Clojure CLI，可从源码或 uberjar 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 room 的消息协调：同一消息可发给函数、人或模型参与者
- agent harness 负责模型与工具循环、上下文管理与 token/花费记账
- SCI 沙箱使 agent 可定义函数、运行测试并跨调用复用
- fork 机制支持在分支上试用变更、评分后再合并或丢弃

## 适用场景

- 用 Clojure 编写由多个 reviewer 协作的审查协调程序
- 通过 MCP 客户端或 Telegram 接入同一 agent 守护进程
- 用自有历史案例 CSV 对候选模型做配对基准测评

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L18: dvergr is a library and a developer daemon. Simmis
> L48: - **An agent harness** runs the model and tool loop,

## 星数曲线

```mermaid
xychart-beta
    title "replikativ/dvergr 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-25"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-12-19 40 → 2026-12-25 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `13f28b238e4d` · [字段定义](../../DATASET.md)*
