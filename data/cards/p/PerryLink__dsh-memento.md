# PerryLink/dsh-memento

⭐ 147 · JavaScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供审批门控、可审计的跨会话记忆插件**

DeepSeek Harness 的社区插件（与官方无关），提供类型安全的 ctx.memory 接缝、本地 SQLite 提供方、memory 工具与冻结快照注入。写入强制经过服务内部审批门（writePolicy ask/auto/off），审计由 approval/asked+decided 审计对、插件审计表与快照行组成；user/agent 两轨 × user-global/workspace 两层 × 按 agentPreset 隔离，每轨每层硬字符预算（user 2000/agent 4000），写满返回结构化错误。另附只读 stdio MCP 服务器供外部客户端检索。零构建步骤，零网络。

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

- 写入强制过服务内部审批门，被拒写也落 *-denied 审计行
- 两轨两层按 agentPreset 隔离，每轨每层硬字符预算，写满报错不截断
- 冻结快照注入 systemPrompt（order -50），会话中途不变
- 只读 stdio MCP 服务器（dsh-memento-mcp）供 Claude/Codex 等客户端检索

## 适用场景

- 让 AI 编码助手跨会话记住用户偏好与项目约定
- 需要每次写入可审批、可追溯审计的团队记忆管理
- 通过 MCP 客户端只读查询本地记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L40: 写下一条值得记住的事，它就在下一次会话开头等着模型——而那次写入过了审批门、留了审计行。、`dsh-memento` 给 DeepSeek Harness 补的是**能力接缝**，不是又一个记忆仓库：一个类型安全的 `ctx.me
> L97: - **审批门不可绕过。** 每条写路径（`add` / `replace` / `remove` / `seed`）都被强制经过服务内部的审批 waterfall，而非工具层。`writePolicy: ask | auto |
> L179: `dsh-memento` 附带一个只读 stdio **MCP 服务器**（`dsh-memento-mcp`），让外部 MCP 客户端（Claude、Codex 等）无需 harness 即可检索记忆库。它通过 newlin

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-22", "2026-11-25", "2026-12-05"]
    y-axis "stars" 140 --> 148
    line [143, 141, 143, 144, 145, 146, 147, 147]
```

2026-11-02 143 → 2026-12-05 147（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3aca908b5d9a` · [字段定义](../../DATASET.md)*
