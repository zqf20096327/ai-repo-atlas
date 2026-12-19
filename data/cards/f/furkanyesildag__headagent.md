# furkanyesildag/headagent

⭐ 6 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/furkanyesildag/headagent) · [官网](https://furkanyesildag.github.io/headagent/) · 个人维护

**多厂商编码 agent 编排 CLI：一个 lead 调度 Claude/Codex/OpenCode 协作**

headagent 是一个零依赖的 npm CLI，把用户已登录的多个编码 agent CLI（Claude Code、Codex CLI、Antigravity、OpenCode，含本地模型）编成一个团队：lead agent 规划分工、把任务派给其他厂商的成员，成员互发消息、共享任务板、用 git worktree 隔离并行改动，可选跨厂商 auditor 复核结果。会话可继续、可跨 agent 交接，.headagent/ 文件夹把共享规则同步为各 agent 的原生格式。要求 Node≥18 和至少一个已登录的 agent CLI，自身不需要 API key，并提供 MCP server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨厂商团队编排：lead 可指挥 GPT/Gemini/Claude/本地模型的成员与 auditor
- agent bus 走 MCP：互发消息、共享任务板、文件租约防编辑冲突
- handoff/continue：会话跨 agent 交接并可随时回到 CLI 继续
- 零依赖，用用户已有登录驱动各 CLI，无需自有 API key

## 适用场景

- 把不同厂商的编码 agent 组成一个团队分工完成开发任务
- 用另一厂商的模型复核 lead 产出的代码
- 在多个 agent 间交接未完成的会话而不丢失上下文

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L4: Talk to one lead and it runs Claude Code, Codex, Antigravity and OpenCode for you: the lead (say Claude Fable 5.2) a
> L42: |**Teams**|`team` · `top`|A lead agent on any model asks you first, splits the goal, assigns tasks to members on ot

## 星数曲线

```mermaid
xychart-beta
    title "furkanyesildag/headagent 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-12 4 → 2026-12-19 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `cb748bf338d3` · [字段定义](../../DATASET.md)*
