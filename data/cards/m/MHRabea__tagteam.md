# MHRabea/tagteam

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/MHRabea/tagteam) · [官网](https://www.npmjs.com/package/tagteam-ai) · 个人维护

**AI 编码代理间的任务交接 CLI：带 Git 校验的上下文保存与恢复**

本地 CLI/MCP 工具，用于在 Claude Code、Codex、Gemini CLI、Cursor、Aider 等 AI 编码代理之间保存和恢复任务交接：记录任务、已完成内容、下一步、测试状态，并与 Git 状态比对检测交接后的提交漂移。通过 hook/MCP 在会话开始注入上下文、按轮次保存检查点；支持路径绑定的守卫规则（会话内拦截、交接时标记、GitHub Action 在 CI 使 PR 失败）、用量限制触发的自动切换下一个代理、保存前的密钥脱敏。经 npm/Homebrew/Scoop 安装，使用用户自己的账号与密钥。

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

- Git 校验的漂移检测：交接后新提交/未提交变更会发出警告
- 结构化交接检查：缺失测试状态或模糊下一步会被反馈给代理修复
- 路径守卫规则三层执行：会话内拦截、交接标记、CI 中使 PR 失败
- 跨 8 个代理工具的统一安装与配置（hook/MCP/rules 文件适配）

## 适用场景

- 切换 Claude Code 与 Codex 时无缝延续同一任务
- 会话被压缩、崩溃或用量限制中断后从检查点恢复
- 团队用 CI 强制执行不可触碰路径等编码规则

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: ### Your AI coding agent stopped mid-task. The next one continues from the exact next step.
> L9: tagteam saves a Git-checked handoff for the next coding session. Use it after compaction, when switching agents, or 
> L156: tagteam fixes all four with a small local CLI.

## 星数曲线

```mermaid
xychart-beta
    title "MHRabea/tagteam 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `25aa4c7bab19` · [字段定义](../../DATASET.md)*
