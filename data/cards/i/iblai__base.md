# iblai/base

⭐ 218 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/iblai/base) · [官网](https://ibl.ai/join) · 组织维护

**ibl.ai 平台的 vibe coding 工具包：快速搭建带 AI 的应用**

面向使用 Claude Code、OpenAI Codex、Cursor 等 coding agent 的开发者：通过 npx 安装一组技能后，由 Spec Kit 从需求描述生成规格与任务，脚手架产出基于 Next.js、TypeScript、Tailwind 的应用，内置 ibl.ai SSO 登录、AI 聊天、用户与组织管理、记忆、分析、计费，依托托管于 iblai.app 的后端；本地或自托管完整平台代码需联系获取许可。技能分 iblai-vibe-*（UI 组件）与 iblai-api-*（REST 无头）两族，并提供部署与跨平台构建命令。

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

- npx skills add 一条命令为 Claude Code/Codex/Cursor 等 agent 安装全部技能
- Spec Kit 从自然语言描述生成规格、计划与任务，经批准后生成代码
- iblai-vibe-*/iblai-api-* 两族技能：UI 组件与 REST 无头调用对应
- Vitest + Playwright 测试、部署与 macOS/Windows/iOS/Android 构建技能

## 适用场景

- 从需求描述快速搭建带 AI 聊天与用户体系的 Next.js 应用
- 在既有应用中添加 ibl.ai 的记忆、分析或计费功能
- 将同一应用构建为桌面与移动多平台版本

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Ship AI-powered apps fast — and run the platform behind them. Backend included.
> L37: **1. Install the skills** in the agent you already use.
> L40: npx skills add iblai/base --all        # Claude Code, OpenAI Codex, Cursor, OpenCode, Copilot …

## 星数曲线

```mermaid
xychart-beta
    title "iblai/base 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-08"]
    y-axis "stars" 217 --> 235
    line [234, 222, 221, 220, 221, 222, 221, 218, 218]
```

2026-11-19 234 → 2026-12-08 218（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f4915d27407f` · [字段定义](../../DATASET.md)*
