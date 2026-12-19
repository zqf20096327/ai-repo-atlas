# Wolfe-Jam/faf-cli

⭐ 48 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Wolfe-Jam/faf-cli) · [官网](https://faf.one) · 个人维护

**为 AI 编程 agent 生成项目上下文文件的 CLI 工具**

faf-cli 从仓库实际技术栈中检测并填充 IANA 注册的 .faf 项目事实文件，再由其导出 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 及 GitHub Copilot 指令文件。提供栈检测与 AI 就绪度评分（0–100%，Trophy 目标 100%）、交互式确认（faf go）、git 历史中的上下文 diff 与 pre-commit 守卫、.fafm 可移植 agent 记忆格式，以及可编译为单文件二进制用于 CI/Docker。要求 Bun 或 Node 22+ 运行。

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

- 从一个 .faf 文件导出 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 与 Copilot 指令
- 栈检测与 AI 就绪度评分（33 插槽引擎，Trophy 100% 目标）
- Git-native：上下文随 clone/fork/checkout 传播，支持 diff/log/hooks
- 支持编译为 darwin/linux/windows 四平台单文件二进制

## 适用场景

- 新仓库快速生成供各 AI 编程工具读取的上下文文件
- 保持 AGENTS.md 等指令文件与项目技术栈同步
- 在 CI/CD 或离线环境中以二进制形式生成项目上下文

## 场景标签

 · 领域:开发工具/AI 编程上下文

## 证据(README 行号)

> L10: The context every AI coding agent reads — authored from your repo's real stack, never guessed.
> L12: One IANA-registered `.faf` file (`application/vnd.faf+yaml`) becomes `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` and `.cu
> L27: - **One file, every agent:** `bunx faf-cli export` and `bunx faf-cli sync` write `AGENTS.md`, `CLAUDE.md`, `GEMINI.

## 星数曲线

```mermaid
xychart-beta
    title "Wolfe-Jam/faf-cli 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-12-06", "2026-12-16", "2026-12-19"]
    y-axis "stars" 43 --> 49
    line [44, 45, 46, 47, 48, 48]
```

2026-11-20 44 → 2026-12-19 48（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f570048d4917` · [字段定义](../../DATASET.md)*
