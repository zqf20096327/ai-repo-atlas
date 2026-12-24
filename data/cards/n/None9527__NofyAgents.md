# None9527/NofyAgents

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/None9527/NofyAgents) · 个人维护 · 中文 README

**面向自主 AI Agent 的 Rust 微内核运行时种子**

用户态微内核种子：不可变 Rust 内核负责持久执行、崩溃可恢复的进程/PTY 隔离、能力下限、token 计账与统一 syscall ABI（nofy.kernel），其上通过声明式、可门控自演化的 userland 生长。针对传统 Agent 框架进程崩溃后状态丢失、审批副作用重复、子 Agent 逃逸预算等问题，提供 SQLite WAL 检查点、幂等键与回滚门控。以 Linux 为主要平台，从源码编译三个二进制运行，开发者预览阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一 syscall ABI：CLI/HTTP/MCP/SDK 100% 同构，43 个 SDK 操作
- nofy-proc-daemon 基于 Linux namespaces/Landlock/seccomp 隔离，PTY 可在 SIGKILL 后存活
- 门控自演化：A/B eval.run + gate.promote 原子升级或自动回滚
- 内置 OpenAI/Anthropic 协议模块及本地推理服务器（sglang/vLLM/Ollama）支持

## 适用场景

- 为需要长时运行的自主 Agent 提供崩溃恢复与持久执行
- 以低上下文开销的 MCP 服务器形式接入 Codex/Claude Code 等客户端
- 在沙箱隔离与预算约束下运行多 Agent 并发会话
- 对运行时自修改（RSI）做门控验证与回滚

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A minimal, durable Rust microkernel, Linux sandbox daemon, and gated self-evolution runtime for autonomous AI agen
> L92: Use `nofy` directly as a low-context-tax MCP server for Codex, Claude Code, Cursor, or custom clients:

## 星数曲线

```mermaid
xychart-beta
    title "None9527/NofyAgents 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-25 39 → 2026-12-24 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7c3d83acd11a` · [字段定义](../../DATASET.md)*
