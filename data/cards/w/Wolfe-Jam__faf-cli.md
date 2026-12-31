# Wolfe-Jam/faf-cli

⭐ 48 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Wolfe-Jam/faf-cli) · [官网](https://faf.one) · 个人维护

**从仓库真实技术栈为 AI 编码 agent 生成上下文文件的 CLI**

faf-cli 从仓库实际声明的技术栈检测并填充 IANA 注册的 project.faf 文件，再由 export/sync 命令生成 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 及 Copilot 指令文件。带 AI 就绪度评分（0–100%，Trophy 100% 机制）、语义 diff、pre-commit 防回归钩子、测试回执 CI 工作流，以及可移植的 .fafm agent 记忆格式。通过 npm/bunx/pnpm 或 Homebrew 分发，也可用 Bun 编译为跨平台单文件二进制。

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

- 一条 .faf 文件生成 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 和 Copilot 指令
- faf score 提供基于 33 个 Mk4 槽位的 AI 就绪度评分
- faf memory 支持 Claude Code 记忆目录转换为 IANA 注册的 .fafm 格式
- 支持编译为 darwin/linux/windows 四平台单文件二进制

## 适用场景

- 新仓库初始化时自动生成 AI agent 上下文文件
- 让团队项目随 git 克隆携带一致的 AI 上下文
- 检查仓库对 AI 编码工具的上下文就绪程度并持续跟踪

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: The context every AI coding agent reads — authored from your repo's real stack, never guessed.
> L27: - **One file, every agent:** `bunx faf-cli export` and `bunx faf-cli sync` write `AGENTS.md`, `CLAUDE.md`, `GEMINI.

## 星数曲线

```mermaid
xychart-beta
    title "Wolfe-Jam/faf-cli 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-16", "2026-12-31"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-12-02 46 → 2026-12-31 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `82925727528e` · [字段定义](../../DATASET.md)*
