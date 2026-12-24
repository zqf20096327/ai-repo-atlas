# clawplays/ospec

⭐ 383 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/clawplays/ospec) · [官网](https://ospec.ai) · 组织维护 · 中文 README

**本地编排 AI 编码 Agent 的工程工作台与控制面**

以本地优先、零 API key 为前提的 AI 工程工作台：复用用户已登录的本地 AI 编码 CLI（Claude Code、Codex、Gemini CLI、OpenCode 等），在隔离 Git worktree 中并发运行最多 6 个对话，提供 DAG 画布并行调度、看板任务树、Diff 审查与合并门禁、内置实时预览。团队侧提供中心化语义与双时态记忆中心（SQLite FTS5 + 向量嵌入）、RBAC、PAT 与 QR/PIN 配对。以 CLI（npm）、Web 服务端与 Electron 桌面客户端、移动端形态分发，要求 Node.js >= 18（Web 服务端 >= 22.5）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 API key：直接复用本地已登录的 AI 编码 CLI（Claude Code/Codex/Gemini/OpenCode 等）
- 每个对话隔离在独立 Git worktree，最多 6 个并发面板
- 团队语义与双时态记忆中心（SQLite FTS5 + 本地向量嵌入），无需向仓库提交 .md 文件
- DAG 画布与 Wave Auto-Pilot：并行派发、自动合并、失败自动重试与手动门禁

## 适用场景

- 在本地统一调度多个 AI 编码 CLI 并并行推进多个任务
- 团队共享架构决策与修复经验，供成员与 Agent 实时检索
- 用 DAG 与门禁流程管理多阶段目标的自动化执行与合并
- 将已有 CLAUDE.md/.cursorrules 等规范无损迁移为 .ospec/ 分层文档

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L48: **Ospec 4.1** (`@clawplays/ospec-cli`) is a local-first, zero-API-key **AI Engineering Workbench, Control-Plane Ser
> L50: Instead of asking for LLM API keys or polluting your clean Git repository with mandatory Markdown boilerplate, Ospe
> L102: - **Built-in Core Runners**: **Claude Code** (`claude`), **OpenAI Codex** (`codex`), and **Antigravity / Gemini CL

## 星数曲线

```mermaid
xychart-beta
    title "clawplays/ospec 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 380 --> 394
    line [391, 392, 393, 392, 393, 381, 382, 383, 383]
```

2026-11-25 391 → 2026-12-24 383（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `bbadb4eefa58` · [字段定义](../../DATASET.md)*
