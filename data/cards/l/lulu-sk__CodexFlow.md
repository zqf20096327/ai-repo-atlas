# lulu-sk/CodexFlow

⭐ 85 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/lulu-sk/CodexFlow) · [官网](https://github.com/lulu-sk/CodexFlow/releases/latest) · 个人维护 · 中文 README

**统一桌面工作台：按项目管理多个 AI 编码 CLI 的会话与历史**

基于 Electron + React + node-pty/xterm 的桌面应用，将 Codex、Claude、Gemini、Antigravity CLI、Grok Build 等终端编码代理整合到一个界面：按项目目录组织会话与历史、一键切换引擎、通过 Git Worktree 并行运行任务、提供完整 Git 面板完成审查到提交、图形化输入框支持粘贴图片/拖拽文件/@ 引用。跨引擎历史中心对原生会话记录做只读增量索引，支持搜索、收藏与一键恢复会话。定位 Windows 11 + WSL/PowerShell 7 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五引擎统一工作台，支持自定义引擎扩展与独立启动命令配置
- 跨引擎历史中心：只读增量索引、全文搜索、Markdown 渲染、一键恢复会话
- Git Worktree 并行工作流，多实例并发面板与合并回收
- 图形化输入框：粘贴图片、拖拽文件、@ 文件引用、全屏输入

## 适用场景

- 在多个 AI 编码 CLI 之间切换并集中管理各项目会话历史
- 用 Git Worktree 让多个代理并行处理不同分支的任务
- 在一个 Git 面板中审查代理改动并完成提交推送

## 场景标签

 · 领域:开发者工具/AI 编码代理管理

## 证据(README 行号)

> L13: > A "Unified Workbench" crafted for **AI Coding Agents** — switch between **Codex / Claude / Gemini / Antigravity C
> L22: 1. **Unified Multi-Engine Workbench (Codex / Claude / Gemini / Antigravity CLI / Grok Build / Terminal + Custom)**
> L26: 3. **Native Git Worktree Parallel Workflow (Designed for Parallel Agents, Recommended)**

## 星数曲线

```mermaid
xychart-beta
    title "lulu-sk/CodexFlow 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-15", "2026-12-22"]
    y-axis "stars" 83 --> 86
    line [85, 84, 85, 85]
```

2026-11-23 85 → 2026-12-22 85（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5826dddc4111` · [字段定义](../../DATASET.md)*
