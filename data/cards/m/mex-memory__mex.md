# mex-memory/mex

⭐ 1,797 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mex-memory/mex) · [官网](https://mexmemory.com) · 组织维护

**为工程师与 AI agent 在仓库内保存并校验团队记忆的 CLI**

MEX 是一个全局安装的 npm CLI，将用户写下的笔记、规则和决策注入到每个新的 Claude Code 与 Codex 会话中：每条笔记附带对代码的检查，当代码使其失效时被扣留不再投喂，改为指向当前代码。笔记保存在本地，通过经人工评审的 git 分支在团队间共享；生成自己的规则文件而不改动 CLAUDE.md/AGENTS.md。限制：会话起始简报仅容纳约 1000 字符；beta 版无 Hub、MCP server 与 skills，仅支持 Claude Code 与 Codex。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 笔记随代码校验，失效笔记被扣留而非投喂给 agent
- 通过 Claude Code/Codex 的 hooks 与规则文件注入每个新会话
- 团队共享走 git 分支评审，无需托管服务、账号或 API key
- mex recall/check 为无模型调用的只读操作

## 适用场景

- 把团队踩坑结论写一次，让后续每次 agent 会话都能看到
- 代码变更后自动拦截已过时的笔记，避免 agent 用错误信息
- 通过 PR 评审方式在团队成员间共享 agent 上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Agents forget between sessions, and the notes you leave them go stale when the code moves. MEX delivers your notes t
> L59: - **Tell it once.** `mex note` saves a fact, rule or decision in your words. It reaches every new Claude Code and C
> L141: - **Telemetry is on by default.** MEX sends anonymous usage counts: never code, file paths, prompts or repo names.

## 星数曲线

```mermaid
xychart-beta
    title "mex-memory/mex 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-28", "2026-12-05"]
    y-axis "stars" 1777 --> 1798
    line [1786, 1778, 1794, 1795, 1796, 1795, 1796, 1797, 1796, 1794, 1795, 1797]
```

2026-11-02 1,786 → 2026-12-05 1,797（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d99602f42621` · [字段定义](../../DATASET.md)*
