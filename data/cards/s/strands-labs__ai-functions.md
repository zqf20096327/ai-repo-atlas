# strands-labs/ai-functions

⭐ 359 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/strands-labs/ai-functions) · [官网](https://strandsagents.com) · 组织维护

**让 Python 函数由 AI agent 执行并带运行时后置校验的库**

Strands AI Functions 是一个 Python 库：用 @ai_function 装饰器声明带类型返回值与 docstring 任务的函数，由 agent 评估调用结果，并通过后置条件在校验失败时自动重试。进一步提供 Lean/Python 证明路径、agent 生成代码以收发原生 Python 对象、有状态 AI Thread 与线程间消息协作、分布式 coordinator/client 执行、CLI 全机运行时，以及按价值与 token 成本选择模型的经济学执行机制。面向希望在 Python 工作流中引入可验证 agent 调用的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后置条件自校验循环，支持 max_attempts 自动重试
- experimental.verified 模块返回 Lean 校验的证明，或编译为无模型调用的机器码
- AI Thread 协议：Claude Code、Kiro、Codex 会话可作为线程加入同一团队
- 分布式部署：CoordinatorClient 经 WebSocket 连接远程 coordinator

## 适用场景

- 在复杂数据处理流水线中对 agent 输出做强类型校验与自动重试
- 把 Claude Code/Codex 等外部 agent 会话纳入统一的多线程协作编排
- 跨进程/跨机器部署多 agent 团队并从 CLI 驱动

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L23: Strands AI Functions is a Python library built around a new abstraction: functions that behave like standard Python
> L162: An AI Function is only one implementation of the thread contract. Anything that implements the small `Spawnable` p

## 星数曲线

```mermaid
xychart-beta
    title "strands-labs/ai-functions 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 352 --> 360
    line [353, 354, 355, 357, 358, 359, 359]
```

2026-12-03 353 → 2027-01-01 359（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `dfafc22867bf` · [字段定义](../../DATASET.md)*
