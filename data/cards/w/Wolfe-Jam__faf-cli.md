# Wolfe-Jam/faf-cli

⭐ 48 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Wolfe-Jam/faf-cli) · [官网](https://faf.one) · 个人维护

**为 AI 编码代理生成统一项目上下文文件的 CLI**

从仓库实际技术栈检测并填充 IANA 注册的 .faf 文件（YAML 格式），再由 export/sync 命令据此生成 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 及 Copilot 指令文件。提供 0–100% 的 AI 就绪度评分（目标 Trophy 100%）、交互式确认（faf go）、语义 diff、pre-commit 防回归钩子、CI Test Receipt 工作流及 .fafm 可移植代理记忆格式。经 npm/npx、bunx、pnpm、Homebrew 分发，也可用 Bun 编译为单文件二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 .faf 文件导出 AGENTS.md、CLAUDE.md、GEMINI.md、.cursorrules 等多种代理上下文文件
- 从仓库清单检测技术栈并给出 33 槽位的就绪度评分（0–100%）
- Git 原生：上下文文件随 clone/fork/checkout 同步，含 diff/log/hooks
- .fafm 可移植代理记忆格式（IANA 注册），支持 Claude 记忆转换

## 适用场景

- 让不同 AI 编码代理共享同一份项目上下文，避免重复描述项目
- 初始化新仓库时自动生成并确认项目事实与目标
- 在 CI 中以 Test Receipt 验证代理上下文与构建命令一致

## 场景标签

 · 领域:开发者工具/AI 编码代理基础设施

## 证据(README 行号)

> L10: The context every AI coding agent reads — authored from your repo's real stack, never guessed.
> L27: - **One file, every agent:** `npx faf-cli export` and `npx faf-cli sync` write `AGENTS.md`, `CLAUDE.md`, `GEMINI.md
> L98: |`faf score`|Check AI-readiness (0–100%)|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `adfd2cb07822` · [字段定义](../../DATASET.md)*
