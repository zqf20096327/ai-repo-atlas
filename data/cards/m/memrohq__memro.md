# memrohq/memro

⭐ 42 · Go · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/memrohq/memro) · [官网](https://memro.co) · 组织维护

**多编码 agent 的共享长期记忆与协调层：跨工具跨机器**

为多个编码 agent（Claude Code、Codex、Cursor、Gemini CLI 等）提供统一长期记忆与协调基础设施：通过 MCP server 提供 remember/recall 两条指令沉淀和检索带日期、可标记被替代的决策记忆；通过每条 prompt 和编辑前触发的 hook 做文件声明，防止两个 agent 同时改同一文件；另有规则注入、跨 agent 消息、实时看板与 memro land 合并保护。部署方式为 Memro Cloud、Docker 自托管或 --offline 纯本地，提供 Python/npm/Go SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server 提供 remember/recall，记忆按日期、标签与替代链组织
- 编辑前 hook 声明文件，阻止跨 folder/worktree/机器/队友的编辑冲突
- 规则一次声明后在每条 prompt 注入所有工具（150/150 vs 58/150 基准）
- npx memro-cli board 实时看板，桌面与移动端同步

## 适用场景

- 同时运行多个编码 agent 时防止互相覆盖编辑
- 让一个工具里做的决策在其他工具和下次会话中被召回
- 团队多人各自跑 agent 时共享项目记忆并保持私有记忆隔离

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: Memro: say it once, every agent remembers. No agent steps on another. One shared memory and one live board for Claud
> L13: **Memro is long-term memory and coordination for coding agents.** Run more than one coding agent and they work blin
> L28: `npx memro-cli connect` adds two things to each tool: an MCP server with `remember` and `recall`, and hooks that ru

## 星数曲线

```mermaid
xychart-beta
    title "memrohq/memro 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 27 --> 43
    line [28, 29, 30, 33, 34, 35, 36, 41, 42]
```

2026-12-02 28 → 2026-12-31 42（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `09b67f422ea5` · [字段定义](../../DATASET.md)*
