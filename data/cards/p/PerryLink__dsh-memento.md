# PerryLink/dsh-memento

⭐ 147 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 组织维护 · 中文 README

**给 DeepSeek Harness 加带审批门与审计的跨会话记忆插件**

面向 DeepSeek Harness 的社区记忆插件：提供类型安全的 ctx.memory 能力接缝、零依赖本地 SQLite 提供方（node:sqlite，WAL，0600 权限）、memory 工具与注入系统提示的冻结快照。记忆按 user/agent 两轨 × user-global/workspace 两层 × agentPreset 隔离，每轨每层有硬字符预算；每条写入经服务内审批门（writePolicy ask/auto/off），审计可从 approval 事件与会话日志重建。另附默认只读、可 opt-in 提案的 stdio MCP 服务器。声明与 DeepSeek 官方无关，无构建步骤。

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

- 写入强制经过服务内部审批门，被拒写入也落审计行
- 两条轨道 × 两个层级 × 按 agentPreset 隔离，硬字符预算，写满返回结构化错误
- 默认只读的 stdio MCP 服务器，外部客户端可检索记忆库
- 内置 mem0 / Hermes memory.md / CLAUDE.md 适配器与协议一致性测试套件

## 适用场景

- 让 AI agent 跨会话记住用户偏好与工作区约定，且每次写入可人工审批
- 通过 Claude Desktop 等 MCP 客户端只读查询本地记忆库
- 在团队中沉淀可审计、可导出/导入的 agent 记忆数据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: 一个类型安全的 `ctx.memory` 接缝 + 本地 SQLite 提供方 + `memory` 工具 + 冻结快照注入：别的记忆插件卖仓库，这个插件卖接缝、写审批门与会话可重建的审计。
> L51: 写下一条值得记住的事，它就在下一次会话开头等着模型——而那次写入过了审批门、留了审计行。、`dsh-memento` 给 DeepSeek Harness 补的是**能力接缝**，不是又一个记忆仓库：一个类型安全的 `ctx.me
> L121: |`memory`|工具|带 Save/Skip 指引的 add/replace/remove/consolidate/query/propose；写入走审批门（propose 只排队提案，批准后才写）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-12-19"]
    y-axis "stars" 144 --> 148
    line [145, 146, 147, 147]
```

2026-11-20 145 → 2026-12-19 147（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5a0ad01746fc` · [字段定义](../../DATASET.md)*
