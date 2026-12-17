# lulu-sk/CodexFlow

⭐ 85 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/lulu-sk/CodexFlow) · [官网](https://github.com/lulu-sk/CodexFlow/releases/latest) · 个人维护 · 中文 README

**统一桌面工作台：按项目管理多个 AI 编程 Agent CLI 会话**

基于 Electron + React 的桌面 GUI，用于统一管理 Codex/Claude/Gemini/Antigravity CLI/Grok Build 等编程 Agent 命令行工具：按项目目录组织会话、顶部栏一键切换引擎、通过 Git Worktree 并行运行多个 Agent 任务、提供完整 Git 面板做审查与提交。功能还包括跨引擎会话历史的只读增量索引与全文搜索、带图片粘贴/@文件引用的图形化输入框、一键恢复历史会话、引擎用量监控与完成通知。支持 WSL 与 PowerShell 等多种执行环境，提供 Windows 安装包与本地构建方式。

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

- 一个界面切换并管理多种 AI 编程 Agent CLI（支持自定义引擎命令）
- Git Worktree 并行工作流：创建→运行→合并→清理
- 跨引擎历史索引：搜索、收藏、Markdown 渲染、一键恢复会话
- 图形化输入增强：粘贴图片、拖入文件、@项目文件引用

## 适用场景

- 同时使用多个 AI 编程 CLI 并按项目目录归类会话
- 用 Git Worktree 让多个 Agent 在不同分支并行改代码
- 在一处搜索、回看并继续之前的 Agent 对话历史
- 在图形界面里完成 diff 审查、暂存与提交

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: > A "Unified Workbench" crafted for **AI Coding Agents** — switch between **Codex / Claude / Gemini / Antigravity C
> L22: 1. **Unified Multi-Engine Workbench (Codex / Claude / Gemini / Antigravity CLI / Grok Build / Terminal + Custom)**
> L29:  Work with local changes without leaving CodexFlow: review side-by-side diffs, stage precise changes, write commits

## 星数曲线

```mermaid
xychart-beta
    title "lulu-sk/CodexFlow 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-03", "2026-12-15", "2026-12-17"]
    y-axis "stars" 83 --> 86
    line [85, 84, 85, 85]
```

2026-11-18 85 → 2026-12-17 85（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f5a04ae1e7c9` · [字段定义](../../DATASET.md)*
