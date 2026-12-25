# ek33450505/claude-agent-team

⭐ 10 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ek33450505/claude-agent-team) · [官网](https://castframework.dev) · 个人维护

**Claude Code 的本地治理层：记录会话、限权守门与成本归因**

基于 Claude Code 原生原语（hooks、subagents、skills、MCP）构建的本地治理层：把每次派发、审查、截断与成本写入本地 SQLite（46 张类型化表），再回读记录用于拦截 commit/push、召回历史事件、按任务归因花费并在派发前估算成本。含 27 个专职 agent 的名册、新鲜上下文代码审查强制门、绕过操作留痕、数据库经 Litestream 复制以抵御 ~/.claude 被删。限制：守卫即 hooks，跳过 hook 发现的会话不受保护。提供 brew、源码与 Claude Code 插件三种安装方式。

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

- 记录→查询→注入→强制：每次派发写入类型化 SQLite 表并可回读注入下一轮
- PreToolUse 守卫拦截 git commit/push 与危险命令，绕过留痕（ack_events）
- cast ask 全文检索历史记录，--semantic 经本地 Ollama 嵌入，数据不出机
- cast cheap 经 claude-code-router + Ollama 将整个会话路由到本地模型

## 适用场景

- 为 Claude Code 会话建立可查询的本地审计记录
- 强制代码变更经独立 code-reviewer 审查后才可提交
- 按任务归因 agent 花费并在派发前估算成本
- 限制 agent 对运行时与受保护目录的破坏性操作

## 场景标签

`Agent 框架` `多智能体` `代码审查` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L20: CAST is a governance layer for Claude Code. It records what your agents did and enforces what they may do next.
> L26:  27 specialist agents that plan, implement, review, test and commit.
> L146: **Local-first.** Code, prompts, memory and the record live on your disk. There is no SaaS, no telemetry

## 星数曲线

```mermaid
xychart-beta
    title "ek33450505/claude-agent-team 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `69bd85ccbb78` · [字段定义](../../DATASET.md)*
