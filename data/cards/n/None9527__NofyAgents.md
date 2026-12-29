# None9527/NofyAgents

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/None9527/NofyAgents) · 个人维护 · 中文 README

**面向自主 AI agent 的 Rust 微内核运行时：持久执行与沙箱隔离**

以用户态微内核形式运行于 Linux 之上的 agent 基础设施：不可变 Rust 内核负责持久执行（SQLite WAL、checkpoint、幂等键）、崩溃可恢复的进程/PTY 沙箱隔离（namespaces、Landlock、seccomp）、权限底线与 token 记账，通过统一的 nofy.kernel syscall ABI 以 CLI、HTTP、MCP、SDK 四种同构入口暴露 43 个操作；可变 userland 通过 A/B 评测、gate.promote 与自动回滚做受控自演化。Linux 为主要目标平台，需 Rust 工具链源码构建 3 个二进制。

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

- 统一 syscall ABI：CLI/HTTP/MCP/SDK 四入口 100% 同构，--toolset 位掩码控制上下文开销
- nofy-proc-daemon 沙箱隔离，nofyd 被 SIGKILL 后 PTY 存活、状态精确恢复
- 声明式 userland 自演化受 SandboxVerifier、A/B eval.run 与自动回滚门控
- 内置 OpenAI/Anthropic 协议模块，兼容 sglang/vLLM/Ollama 等本地推理服务

## 适用场景

- 为长时间运行的自主 agent 提供崩溃可恢复的持久执行环境
- 以低上下文开销的 MCP 服务器接入 Codex/Claude Code/Cursor 等客户端
- 需要权限底线与预算记账的多 agent 并发执行
- 在门控流程下进行 agent userland 的 A/B 评测与版本晋升

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Nofy is neither a bare-metal kernel replacing Linux nor another prompt-chaining agent framework. It is a **user-spac
> L20: |**Tooling & MCP Context Tax**|Bloated per-client schemas and duplicated glue|Single Code-First syscall ABI (`nofy.
> L52: 6. **Provider-Agnostic Model Support (Cloud & Local LLMs)**

## 星数曲线

```mermaid
xychart-beta
    title "None9527/NofyAgents 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-30 39 → 2026-12-29 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c32e3549e0cf` · [字段定义](../../DATASET.md)*
