# PerryLink/dsh-memento

⭐ 147 · JavaScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 个人维护 · 中文 README

**DeepSeek Harness 的跨会话记忆插件：审批门+审计链**

为 DeepSeek Harness 提供 `ctx.memory` 能力接缝的社区插件：本地 SQLite 存储/memory 工具/冻结快照注入/MCP 只读入口，覆盖 user 与 agent 两条轨道 × user-global 与 workspace 两层，并按 agentPreset 隔离，每轨每层有硬字符预算。关键机制是服务内部审批门（writePolicy ask/auto/off），每次写入落审计行，写满返回结构化错误而非截断。面向 DeepSeek Harness 用户；README 标注与 DeepSeek 官方无关，需宿主支持 DSH 插件体系。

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

- 服务内部审批门：每条写路径强制审批，被拒写同样落审计行
- 两轨 × 两层 × 按 agent 隔离，每层硬字符预算（默认 user 2000 / agent 4000）
- 冻结快照注入系统提示，条目带 source/scope 数据边界标签
- 附带默认只读、可选 propose 的 stdio MCP 服务器

## 适用场景

- 让 agent 跨会话记住用户偏好与环境约定
- 要求每次记忆写入都有人工审批与可重建审计
- 通过 MCP 客户端只读检索本地记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: 一个类型安全的 `ctx.memory` 接缝 + 本地 SQLite 提供方 + `memory` 工具 + 冻结快照注入：别的记忆插件卖仓库，这个插件卖接缝、写审批门与会话可重建的审计。
> L51: 写下一条值得记住的事，它就在下一次会话开头等着模型——而那次写入过了审批门、留了审计行。、`dsh-memento` 给 DeepSeek Harness 补的是**能力接缝**，不是又一个记忆仓库：一个类型安全的 `ctx.me

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-25", "2026-12-17"]
    y-axis "stars" 144 --> 148
    line [145, 146, 147, 147]
```

2026-11-18 145 → 2026-12-17 147（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9b44e2bf0739` · [字段定义](../../DATASET.md)*
