# indigokarasu/chronicle-agent-context-and-memory

⭐ 14 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/indigokarasu/chronicle-agent-context-and-memory) · 个人维护

**为 Hermes 等 agent 提供本地持久化长期记忆与上下文压缩**

以 Hermes 插件形式提供的本地优先记忆组件，数据存于 SQLite，无需账号、API key 或托管服务。占据 memory provider 与 context engine 两个插槽：前者跨会话捕获并检索对话事实、情节与原始轮次，后者在压缩前将内容归档、可逐字节恢复。记忆采用事件溯源并带出处、更正、遗忘与访问控制工具；无嵌入模型时可回退全文检索，证据不足时选择弃答。另提供 MCP memory server 供 Claude Code 等其他 agent 共用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 SQLite 存储，无必需服务、账号或 API key
- 压缩前先持久化 span，归档内容可逐字节恢复
- 事件溯源记忆，带出处、历史、更正、遗忘与访问控制工具
- MCP memory server 让 Claude Code、Muse 等多个 agent 共享同一记忆

## 适用场景

- 让 Hermes agent 在重启与长对话后仍记住用户偏好与决定
- 避免上下文压缩丢失关键信息
- 多个本地 agent 共享同一份长期记忆并分权限访问

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: Chronicle gives your Hermes agent durable long-term memory and safer working-memory
> L17: your machine in SQLite; relevant memories come back when they are useful.
> L65: Claude Code, Muse and any other agent that speaks MCP can use the same memory through the

## 星数曲线

```mermaid
xychart-beta
    title "indigokarasu/chronicle-agent-context-and-memory 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-07", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-03 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b9f72137b10c` · [字段定义](../../DATASET.md)*
