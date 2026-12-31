# Mehedi-Hasan-Abir/ai-coding-harness-kit

⭐ 3 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Mehedi-Hasan-Abir/ai-coding-harness-kit) · [官网](https://mhabir.dev/blog/ai-coding-harness/) · 个人维护

**给 AI 编码代理提供跨会话持久记忆与技能的开发者工具包**

一个可移植的工具包，用四个 Markdown 文件（AGENTS.md、SESSION.md、CHECKLIST.md、HANDOFF.md）把 AI 编码代理的项目记忆存进仓库，随 git 版本化；附五个遵循 SKILL.md 格式的可复用技能（setup/log/verify/handoff/resume）、提示词模板与一个无依赖 CLI，并通过 MCP 服务器向代理提供 7 个读写 harness 的工具。面向使用 Claude Code、Codex、Cursor 等 AI 编码工具的开发者；代理每次会话按固定循环读取和更新这些文件，实现多代理接力与工作交接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四文件（AGENTS/SESSION/CHECKLIST/HANDOFF）构成仓库内的代理记忆机制
- MCP 服务器提供 harness_status/log/set_next/handoff 等 7 个工具，无依赖
- 五个 SKILL.md 格式技能，覆盖初始化、记录、验证、交接与恢复
- 支持 npx/npm/curl 脚本/手动复制等多种安装方式，不覆盖已有文件

## 适用场景

- 隔月重启项目时让代理读 SESSION.md 接续上下文
- 多个 AI 编码代理在同一项目上分工接力、共享一份记录
- 把当前工作干净交接给同事或另一个工具

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: A portable toolkit for persistent AI coding context, reusable skills, project workflows, and cross-session continuit
> L59: **MCP server (Cursor, Windsurf, Antigravity, VS Code, Claude, Codex, any MCP client).** Gives the agent tools to re
> L189: Yes: `npx -y ai-coding-harness-kit mcp`. It provides 7 tools (`harness_status`, `harness_log`, `harness_set_next`,

## 星数曲线

```mermaid
xychart-beta
    title "Mehedi-Hasan-Abir/ai-coding-harness-kit 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `71110a25b76e` · [字段定义](../../DATASET.md)*
