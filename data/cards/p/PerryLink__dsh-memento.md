# PerryLink/dsh-memento

⭐ 147 · JavaScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 个人维护 · 中文 README

**给 DeepSeek Harness 加审批门控跨会话记忆的插件**

面向 DeepSeek Harness 的社区记忆插件：提供类型安全的 ctx.memory 服务接缝、零依赖本地 SQLite 提供方（node:sqlite，WAL，0600 权限）、memory 工具与会话启动时的冻结快照注入。写入走服务内部审批门（writePolicy ask/auto/off），两轨两层各有硬字符预算（user 2000 / agent 4000），审计由审批对与插件审计表构成。另附带只读 stdio MCP 服务器供外部客户端检索，支持 mem0 / Hermes / CLAUDE.md 格式适配器。通过 dsh plugin 命令或 DSH Desktop 市场安装。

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

- 写入经服务内部审批门，被拒写入也落审计行
- 两轨×两层×按 agentPreset 隔离，每轨每层硬字符预算，写满返回结构化错误
- 附带只读 stdio MCP 服务器（dsh-memento-mcp）供 Claude Desktop 等外部客户端检索
- 内置 mem0 / hermes-memory-md / claude-code-memory-md 适配器与协议一致性测试套件

## 适用场景

- 让 agent 跨会话记住用户偏好与工作区约定
- 需要对每条记忆写入留审批与审计痕迹的团队环境
- 用 Claude Desktop 等 MCP 客户端只读查询既有记忆库
- 把 mem0 或 CLAUDE.md 风格记忆迁移进本地 SQLite 存储

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L40: 写下一条值得记住的事，它就在下一次会话开头等着模型——而那次写入过了审批门、留了审计行。、`dsh-memento` 给 DeepSeek Harness 补的是**能力接缝**，不是又一个记忆仓库：一个类型安全的 `ctx.me
> L9: 一个类型安全的 `ctx.memory` 接缝 + 本地 SQLite 提供方 + `memory` 工具 + 冻结快照注入：别的记忆插件卖仓库，这个插件卖接缝、写审批门与会话可重建的审计。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-22", "2026-11-25", "2026-12-07"]
    y-axis "stars" 140 --> 148
    line [141, 143, 144, 145, 146, 147, 147]
```

2026-11-07 141 → 2026-12-07 147（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7e4dad8beced` · [字段定义](../../DATASET.md)*
