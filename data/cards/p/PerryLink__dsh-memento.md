# PerryLink/dsh-memento

⭐ 147 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 个人维护 · 中文 README

**给 DeepSeek Harness 提供审批门控、可审计的跨会话记忆插件**

dsh-memento 是面向 DeepSeek Harness（DSH）的社区插件（声明与官方无关），提供类型安全的 ctx.memory 接缝、本地 SQLite 提供方（node:sqlite、WAL、0600）、memory 工具与冻结快照注入。记忆分 user/agent 两轨 × user-global/workspace 两层并按 agentPreset 隔离，每轨每层有硬字符预算；所有写入强制经过服务内审批门（writePolicy ask/auto/off），审批对与插件审计表可重建审计链。附带默认只读的 stdio MCP 服务器供 Claude 等外部客户端检索，无构建步骤。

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

- 服务内审批门：每条写路径强制经审批 waterfall，被拒写也落审计行
- 两轨×两层×按 agentPreset 隔离，每轨每层硬字符预算（默认 user 2000/agent 4000）
- 冻结快照注入 systemPrompt 段，条目带 [source:][scope:] 数据边界标签
- 附带默认只读、可选 propose 的 stdio MCP 服务器（NDJSON/JSON-RPC 2.0）

## 适用场景

- 让 DSH agent 在下次会话开头记住用户与环境事实
- 要求每次记忆写入经人工审批并留审计痕的团队
- 用 Claude Desktop 等 MCP 客户端只读检索 DSH 记忆库
- 通过适配器导入 mem0/CLAUDE.md/Hermes memory.md 格式的既有记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L34:  社区插件，与 DeepSeek 官方无关。唯一仓库：<https://github.com/PerryLink/dsh-memento>（Gitee 为镜像）。
> L51: 写下一条值得记住的事，它就在下一次会话开头等着模型——而那次写入过了审批门、留了审计行。、`dsh-memento` 给 DeepSeek Harness 补的是**能力接缝**，不是又一个记忆仓库：一个类型安全的 `ctx.me
> L110: - **审批门不可绕过。** 每条写路径（`add` / `replace` / `remove` / `seed`）都被强制经过服务内部的审批 waterfall，而非工具层。`writePolicy: ask | auto 

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-20"]
    y-axis "stars" 144 --> 148
    line [145, 146, 147, 147]
```

2026-11-21 145 → 2026-12-20 147（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `242e2375f1d3` · [字段定义](../../DATASET.md)*
