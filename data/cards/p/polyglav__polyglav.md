# polyglav/polyglav

⭐ 26 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/polyglav/polyglav) · [官网](https://polyglav.com/) · 个人维护

**终端里的多智能体任务运行时：描述目标即拆步执行**

运行在终端的 AI agent 工具：用户描述一个目标后，它拆分为步骤并为每步引入专门的 agent 顺序执行，结果在 agent 之间传递。可用 REPL、CLI、HTTP API 或 MCP 驱动，支持无头定时运行与多 agent fleet 监管；能自建角色、团队、技能，也可由其他 agent 经 API/MCP 定义。零依赖纯 Python 标准库实现，密钥与会话以文本存于本地磁盘，工具调用受允许/询问/拒绝权限控制。MIT 许可，经安装脚本或 pipx 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个目标拆解为多个专家 agent 顺序执行并传递结果
- REPL/CLI/HTTP API/MCP 四种驱动方式，UI 可选
- Ollama、OpenAI、Groq、Anthropic 或任意 OpenAI 兼容端点自动匹配
- 零依赖：纯 Python 标准库，无第三方包

## 适用场景

- 让规划器、程序员、审查者接力完成一个代码改动
- 用 cron 定时任务自动刷新文档或汇总日志
- 经 API 从脚本或 CI 驱动同一 agent 循环
- 多个目录各配一个 agent，用 fleet supervisor 统一监管

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: Polyglav is an AI agent that lives in your terminal. You describe an outcome once, it breaks the job into steps, br
> L20: - **The UI is optional** - drive it from the REPL, CLI, HTTP API, or MCP. A web UI, an IDE, or another agent can be
> L22: - **Grows with you** - reusable roles, skills, and plugins, durable plans and todos, bounded memory, scheduled jobs

## 星数曲线

```mermaid
xychart-beta
    title "polyglav/polyglav 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-10", "2026-12-22", "2026-12-31"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-12-02 23 → 2026-12-31 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `b7b0b79023a0` · [字段定义](../../DATASET.md)*
