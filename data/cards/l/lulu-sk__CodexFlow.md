# lulu-sk/CodexFlow

⭐ 85 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/lulu-sk/CodexFlow) · [官网](https://github.com/lulu-sk/CodexFlow/releases/latest) · 个人维护

**统一管理多个 AI 编码 CLI 代理的桌面工作台**

基于 Electron + React 的桌面应用，把多个 AI 编码代理 CLI（Codex / Claude / Gemini / Antigravity CLI / Grok Build 及自定义引擎）集中到一个图形工作台：按项目目录组织会话、通过 Git Worktree 并行运行任务、提供完整 Git 面板做审查与提交、跨引擎历史记录索引与一键续聊，输入框支持粘贴图片/拖拽文件/@项目文件。仅支持 Windows 与 WSL 环境，需至少一个可运行的代理 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键切换多个引擎，各自可配置启动命令与执行环境（WSL/PowerShell 7/CMD）
- 跨引擎历史记录只读增量索引，支持摘要与全文搜索、Markdown 渲染
- 基于 Git Worktree 的多引擎并行工作流，含进度面板与合并回收
- 图形化输入框：粘贴图片、拖拽文件、@ 项目文件、定时与重复消息

## 适用场景

- 在多个 AI 编码 CLI 之间切换并按项目统一管理会话与历史
- 用 Git Worktree 让多个代理并行处理不同任务后合并结果
- 在 GUI 中编写富提示词（图片、文件引用）驱动编码代理
- 不离开应用完成代理输出的 diff 审查、暂存与提交

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: > A "Unified Workbench" crafted for **AI Coding Agents** — switch between **Codex / Claude / Gemini / Antigravity C
> L22: 1. **Unified Multi-Engine Workbench (Codex / Claude / Gemini / Antigravity CLI / Grok Build / Terminal + Custom)**
> L65: - At least one AI Programming Agent CLI runnable in WSL or PowerShell (for example `codex`, `claude`, `gemini`, `ag

## 星数曲线

```mermaid
xychart-beta
    title "lulu-sk/CodexFlow 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-03", "2026-12-15", "2026-12-18"]
    y-axis "stars" 83 --> 86
    line [85, 84, 85, 85]
```

2026-11-19 85 → 2026-12-18 85（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `23899ada15b1` · [字段定义](../../DATASET.md)*
