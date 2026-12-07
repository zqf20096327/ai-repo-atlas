# Wolfe-Jam/faf-cli

⭐ 47 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Wolfe-Jam/faf-cli) · [官网](https://faf.one) · 组织维护

**从代码仓库生成 AI 编码 agent 上下文文件的 CLI**

读取仓库真实技术栈，填充 IANA 注册的 .faf 格式项目上下文文件，并由此生成 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 与 GitHub Copilot 指令文件。提供栈检测与评分（0–100% 的 AI-readiness 分级）、交互式确认（faf go）、git 原生版本化、语义 diff、pre-commit 防回归钩子、CI Test Receipt 工作流，以及 .fafm 便携 agent 记忆格式与 Claude 记忆目录转换。通过 npm/bunx/pnpm/Homebrew 分发，需 Node 22+，可用 Bun 编译为单文件二进制。面向使用 AI 编码 agent 的开发者。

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

- 一个 .faf 文件导出 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 及 Copilot 指令
- 栈检测与 AI-readiness 评分（Trophy 100% 至 White 0% 共 8 级）
- 支持 Python、Cargo、Go、Maven 等多栈从 manifest 读取项目名与描述
- .fafm 记忆格式可转换 Claude Code 记忆目录

## 适用场景

- 为接入 AI 编码 agent 的仓库维护统一的项目上下文
- 多 agent（Claude/Copilot/Cursor/Gemini）场景下避免手工重复编写各格式文件
- 用 git diff/log 跟踪 AI 上下文的演变

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10: The context every AI coding agent reads — authored from your repo's real stack, never guessed.
> L12: One IANA-registered `.faf` file (`application/vnd.faf+yaml`) becomes `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` and `.cu
> L27: - **One file, every agent:** `npx faf-cli export` and `npx faf-cli sync` write `AGENTS.md`, `CLAUDE.md`, `GEMINI.md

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `08cf972e8487` · [字段定义](../../DATASET.md)*
