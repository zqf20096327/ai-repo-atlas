# Wolfe-Jam/faf-cli

⭐ 46 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Wolfe-Jam/faf-cli) · [官网](https://faf.one) · 个人维护

**为开发者从代码库生成 AI agent 上下文文件的 CLI**

面向 AI 编码 agent 的项目上下文工具：读取仓库真实技术栈，写入 IANA 注册的 .faf 格式文件，再导出为 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 及 Copilot instructions 等文件。提供栈检测、AI-readiness 评分（33 槽位、0-100% 分级）、与代码同版本的 git 原生管理、语义 diff、pre-commit 防回归钩子、CI 测试回执生成，以及 .fafm 格式的 agent 记忆转换。通过 npm/brew 分发，可用 Bun 编译为跨平台单二进制。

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

- 一个 .faf 文件导出 AGENTS.md/CLAUDE.md/GEMINI.md/.cursorrules/Copilot instructions
- 33 槽位评分体系（0-100%，Trophy/Gold/Bronze 等分级）与 AI-readiness 打分
- git 原生版本化：语义 diff、score 时间线、pre-commit 上下文回归钩子
- .fafm 记忆格式与 Claude Code memory 目录互转

## 适用场景

- 给接入 Claude Code/Cursor 等 agent 的仓库生成统一上下文文件
- 把 AI 项目上下文纳入 git 版本管理并防止漂移
- 在 CI 中输出测试回执并校验上下文完整性

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: ### The context every AI coding agent reads — authored from your repo, never guessed.
> L53: ## Install
> L90: |`faf export`|Author `AGENTS.md` (with the release gate and CI checks), `GEMINI.md`, `.cursorrules` and the Copilot

## 星数曲线

```mermaid
xychart-beta
    title "Wolfe-Jam/faf-cli 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-23", "2026-11-25", "2026-12-04"]
    y-axis "stars" 41 --> 47
    line [43, 42, 44, 45, 46, 46]
```

2026-11-01 43 → 2026-12-04 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `ab9f2a758bb0` · [字段定义](../../DATASET.md)*
