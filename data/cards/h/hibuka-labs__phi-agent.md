# hibuka-labs/phi-agent

⭐ 14 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/hibuka-labs/phi-agent) · [官网](https://docs.phiagent.dev) · 组织维护

**Rust AI Agent 框架：提供运行时与编排，工具由开发者自备**

以 Rust crate 形式分发的 Agent 运行时框架，内置 agent loop、会话管理、流式事件、工具路由与审批钩子，本身不带任何应用工具，文件工具与 MCP 默认开启，shell、多 Agent、浏览器等经 feature flag 按需启用；每次 LLM 调用与工具执行记录为 JSONL，支持会话快照。编译为单一二进制，提供 CLI 与 REPL 模式，基于 agent-base 与 agent-works 两个 crate 构建。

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

- 零内置应用工具，工具集由用户自定义，内核工具经 feature flag 选择启用
- 每次 LLM 调用与工具执行记录 JSONL，会话可快照、可追溯
- 编译为单一二进制，提供 CLI 与 REPL 模式
- 生态分三个 crate：agent-base（内核）、agent-works（MCP/Skills）、phi-agent（完整框架）

## 适用场景

- 用 Rust 构建带自定义工具的 AI Agent 应用
- 通过 MCP 协议接入外部工具服务器
- 以单二进制 CLI/REPL 形式在本地运行 Agent
- 需要审计每步 LLM 调用与工具执行的场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Rust AI Agent runtime framework — orchestration, sessions, streaming all built-in. You only define tools, prompts, 
> L63: **Your domain, your rules.** Agent loop, session management, streaming events, tool routing, approval hooks — the f

## 星数曲线

```mermaid
xychart-beta
    title "hibuka-labs/phi-agent 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `741581bae2c3` · [字段定义](../../DATASET.md)*
