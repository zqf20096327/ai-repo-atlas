# Govcraft/emergent

⭐ 27 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Govcraft/emergent) · [官网](https://www.rodriguez.today/articles/how-do-you-know-your-ai-agent-did-the-right-thing) · 组织维护

**面向 AI Agent 与其调用工具的事件驱动运行时，用策略决定动作**

Emergent 是一个事件驱动运行时：Agent 将拟执行的动作作为事件提出，由 Cedar 策略、经验证的身份和事件日志判定是否执行；引擎拒绝任何超出声明范围的事件发布。运行时基于 Rust，单机（Linux/macOS）运行，使用 Unix socket 传递事件、SQLite 记录历史，无需消息代理或数据库服务器。以 TOML 声明每个进程发布/订阅的事件，提供 Python、TypeScript 和 Go SDK，内置 marketplace 安装 primitive。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Cedar 策略 + 验证身份对 Agent 提议动作做授权判定
- SQLite 记录提议、决策与被拦截的越权发布尝试，可按 run ID 审计
- Rust 引擎，Python/TypeScript/Go SDK，TOML 声明事件拓扑
- marketplace 提供适配器，可将工作流告警接入 Claude Code

## 适用场景

- 限制 AI Agent 只能执行策略允许的工具动作并留审计痕迹
- 多个工具订阅同一事件并在不同时间返回结果的工作流
- 在提示注入场景下拦截 Agent 自行发布越权事件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Give an AI agent real tools without letting the model decide what it is
> L19: Agents are one kind of step. Command-line tools, services and programs in
> L22: It all runs on one Linux or macOS machine with no broker or database server
> L68: The engine runs on **one machine**. It uses Unix sockets for delivery and

## 星数曲线

```mermaid
xychart-beta
    title "Govcraft/emergent 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 23 --> 28
    line [24, 26, 27, 27]
```

2026-12-18 24 → 2026-12-24 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b0f6f90eaadd` · [字段定义](../../DATASET.md)*
