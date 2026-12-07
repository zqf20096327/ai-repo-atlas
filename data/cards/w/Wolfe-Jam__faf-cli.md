# Wolfe-Jam/faf-cli

⭐ 47 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Wolfe-Jam/faf-cli) · [官网](https://faf.one) · 个人维护

**从仓库真实技术栈为 AI 编码 agent 生成上下文文件的 CLI**

从本地仓库检测真实技术栈，写入 IANA 注册的 .faf 格式文件（project.faf），并从中导出 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 及 GitHub Copilot 指令文件。提供栈检测与 0–100% AI-ready 评分（33 槽位）、交互确认（faf go）、语义 diff、git hooks 防回归、.fafm 便携 agent 记忆转换、CI Test Receipt 等命令。经 npx/bunx/pnpm/brew 分发，需 Node 22+，可编译为单文件二进制。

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

- 一条 .faf 文件导出 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 及 Copilot 指令
- 栈检测与 AI-ready 评分（0–100%，33 个 Mk4 槽位）
- .fafm 便携 agent 记忆格式，可从 Claude Code memory 目录转换
- git-native：上下文随 clone/fork/checkout 传播，支持 diff/log/hooks

## 适用场景

- 新仓库初始化时自动生成项目 AI 上下文文件
- 团队统一维护多 agent 工具的指令文件来源
- 对任意公开 GitHub 仓库快速生成 project.faf

## 场景标签

`Agent 记忆` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L10: The context every AI coding agent reads — authored from your repo's real stack, never guessed.
> L27: - **One file, every agent:** `npx faf-cli export` and `npx faf-cli sync` write `AGENTS.md`, `CLAUDE.md`, `GEMINI.md
> L38: |**3. Write**|`npx faf-cli export` · `npx faf-cli sync`|`AGENTS.md`, `GEMINI.md`, `.cursorrules` and Copilot's inst

## 星数曲线

```mermaid
xychart-beta
    title "Wolfe-Jam/faf-cli 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-23", "2026-11-25", "2026-12-06", "2026-12-07"]
    y-axis "stars" 41 --> 48
    line [42, 44, 45, 46, 47, 47]
```

2026-11-07 42 → 2026-12-07 47（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `9c2d07c66bec` · [字段定义](../../DATASET.md)*
