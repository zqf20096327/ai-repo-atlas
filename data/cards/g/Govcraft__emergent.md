# Govcraft/emergent

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Govcraft/emergent) · [官网](https://www.rodriguez.today/articles/how-do-you-know-your-ai-agent-did-the-right-thing) · 个人维护

**为 AI agent 提供事件驱动编排与 Cedar 策略权限控制的 Rust 引擎**

以事件驱动方式编排 AI agent 与命令行工具：agent 将动作作为事件提出，由 Cedar 策略、经验证的 agent 身份与声明规则决定是否执行，未授权事件被引擎拒绝。SQLite 记录提案、决策与被拦截的越权尝试，可按 run ID 审计。工具、服务与多种语言程序以同一 TOML 声明事件发布/订阅方式接入，单机（Linux/macOS）运行，无需消息代理或数据库服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Cedar 策略 + 验证身份决定 agent 动作是否执行
- SQLite 记录提案、决策与被拦截的越权尝试以供审计
- TOML 声明事件拓扑，支持 Rust/Python/TypeScript/Go/C# 原语混合
- 单机运行，使用 Unix socket 与 SQLite，无需 broker

## 适用场景

- 给 agent 接入真实工具并限制其可执行的操作范围
- 审计 agent 在每次会话中尝试过哪些动作
- 多个工具订阅同一事件、结果异步到达的工作流

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L6: Emergent takes that decision out of the prompt. The agent proposes each
> L19: Agents are one kind of step. Command-line tools, services and programs in
> L56: Consider Emergent when an agent's actions need a decision the agent cannot

## 星数曲线

```mermaid
xychart-beta
    title "Govcraft/emergent 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 23 --> 29
    line [24, 26, 27, 28, 28]
```

2026-12-18 24 → 2027-01-02 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `34004c909c02` · [字段定义](../../DATASET.md)*
