# madebywild/agent-harness

⭐ 16 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/madebywild/agent-harness) · [官网](https://www.npmjs.com/package/@madebywild/agent-harness-framework) · 组织维护

**从单一来源统一管理多家 AI 编码代理配置的 CLI 工具**

TypeScript 编写的 CLI 与库，将提示词片段、技能、MCP 配置、子代理等 agent 配置收敛到 `.harness/src/` 单一来源，经 `npx harness apply` 渲染为 Codex、Claude Code、GitHub Copilot、Cursor 各自的原生配置文件，避免多平台手工同步。采用类似 shadcn 的源码所有权模式，支持从 git registry 拉取共享实体、preset 一键引导、U-Haul 导入既有配置、watch 自动重生成，并提供 doctor/migrate 的 schema 版本管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一来源配置一次编写，同时输出多家代理的原生格式
- git registry 共享实体以完整源码落地，可检查、修改、提交
- U-Haul 一步导入既有 CLAUDE.md/AGENTS.md/.mcp.json 并按优先级解决冲突
- watch 模式监听文件变更自动重新生成

## 适用场景

- 团队在 monorepo 中统一维护多套编码代理配置
- 将已有 CLAUDE.md、AGENTS.md 等配置迁移到统一结构
- 通过共享 registry 让多个项目复用同一套提示词与技能

## 场景标签

 · 领域:开发工具/AI 代理配置管理

## 证据(README 行号)

> L10: Unified AI agent configuration management for Codex, Claude, Copilot, and Cursor. The Shadcn for agent harnesses.
> L12: Agent Harness is a TypeScript CLI tool and library that manages AI agent configurations (composable prompt sections
> L18: Install Agent Harness in a project, then add a skill, prompt section, MCP config, subagent, or hook once under `.ha

## 星数曲线

```mermaid
xychart-beta
    title "madebywild/agent-harness 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-30 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `889d1d16507d` · [字段定义](../../DATASET.md)*
