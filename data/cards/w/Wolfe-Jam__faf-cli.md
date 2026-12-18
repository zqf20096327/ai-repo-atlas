# Wolfe-Jam/faf-cli

⭐ 48 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Wolfe-Jam/faf-cli) · [官网](https://faf.one) · 个人维护

**为 AI 编码 agent 生成项目上下文文件的 CLI**

faf-cli 从仓库实际技术栈生成 IANA 注册的 .faf 格式文件（project.faf），再由此导出 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 及 Copilot instructions 等 AI agent 上下文文件。工作流分检测（auto）、确认（go）、写入（export/sync）三步，提供 0–100% 的 AI-readiness 评分与分级、git 历史中的上下文 diff、pre-commit 钩子、Test Receipt CI 流程、.fafm 便携 agent 记忆格式及 MCP server 变体识别。面向使用 AI 编码工具的开发者。安装方式包括 npm/npx、bunx、pnpm dlx 与 Homebrew，也可用 Bun 编译为单文件二进制。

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
- 从仓库 manifest 检测技术栈并给出 0–100% AI-readiness 评分（33 槽位）
- 支持 .fafm 便携 agent 记忆格式与 MCP server 类型（stateless/database）识别
- 提供编译为四平台单文件二进制的途径

## 适用场景

- 为新仓库自动生成供 AI agent 读取的项目上下文文件
- 让 AI 编码工具不必每次重新了解项目技术栈
- 在 CI/CD 或离线环境中以单二进制方式提供项目上下文工具

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: The context every AI coding agent reads — authored from your repo's real stack, never guessed.
> L27: - **One file, every agent:** `bunx faf-cli export` and `bunx faf-cli sync` write `AGENTS.md`, `CLAUDE.md`, `GEMINI.
> L36: |**1. Detect**|`bunx faf-cli auto`|`project.faf` with your stack detected and scored, plus suggestions for the goal

## 星数曲线

```mermaid
xychart-beta
    title "Wolfe-Jam/faf-cli 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-25", "2026-12-06", "2026-12-16", "2026-12-18"]
    y-axis "stars" 43 --> 49
    line [44, 45, 46, 47, 48, 48]
```

2026-11-19 44 → 2026-12-18 48（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e70b32b4a02d` · [字段定义](../../DATASET.md)*
