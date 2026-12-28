# adrijshikhar/cxstatusline

⭐ 19 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/adrijshikhar/cxstatusline) · [官网](https://cxstatusline.adrijshikhar.dev/) · 个人维护

**为 OpenAI Codex CLI 提供可定制的状态栏与状态行**

cxstatusline 通过注册为 Codex 自带的 status line provider，在其终端界面底部渲染 1-3 行状态信息，不修改或替换 Codex 本体。显示内容包括当前模型、reasoning effort、上下文 token 窗口（k/200k）、会话时长、用量配额与重置倒计时、Git 分支与变更计数等，提供 34 个内置组件、10 种 Powerline 主题与终端内交互式 TUI 配置器及网页 Playground。通过 npm 全局安装，需 Codex 0.178.0+、Node.js 22+，仅支持 macOS 与 Linux，提供 update/revert/doctor 命令管理与排障。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 34 个内置组件：模型遥测、token 速度、Git 状态、用量配额与重置倒计时
- 终端内交互式 TUI 配置器与网页 Playground，实时预览布局
- 通过 Codex 原生 status line provider 机制注册，不补丁、不编译、不修改 Codex 本体
- update/revert 命令及备份机制，支持多 CODEX_HOME

## 适用场景

- 在 Codex CLI 会话中实时查看模型、上下文 token 与用量限额
- 在 Codex 提示符下监控 Git 分支与变更状态
- 用 TUI 或网页 Playground 自定义状态栏主题与组件布局

## 场景标签

 · 领域:开发者工具/终端增强

## 证据(README 行号)

> L17: A customizable footer for OpenAI's Codex CLI, shown through Codex's own status line feature. Codex stays as you ins
> L133: Codex has its own status line feature: it asks a "status line provider" for the footer. `cxstatusline install` reg
> L30: **cxstatusline** is a configurable statusline & status bar for the OpenAI Codex CLI, with one to three rows.

## 星数曲线

```mermaid
xychart-beta
    title "adrijshikhar/cxstatusline 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-18", "2026-12-28"]
    y-axis "stars" 15 --> 20
    line [16, 18, 19, 19]
```

2026-11-29 16 → 2026-12-28 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `103c43386c41` · [字段定义](../../DATASET.md)*
