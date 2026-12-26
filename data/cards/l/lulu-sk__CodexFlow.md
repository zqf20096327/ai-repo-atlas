# lulu-sk/CodexFlow

⭐ 84 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/lulu-sk/CodexFlow) · [官网](https://github.com/lulu-sk/CodexFlow/releases/latest) · 个人维护 · 中文 README

**给 AI 编码 agent 用户的统一桌面工作台，管理多引擎会话**

基于 Electron + React 的桌面应用，把 Codex / Claude / Gemini / Antigravity CLI / Grok Build 等编码 agent CLI 整合进一个图形界面：按项目目录组织会话，通过 Git Worktree 并行运行多个 agent 任务，提供完整 Git 面板做审查与提交，跨引擎聚合历史记录并支持一键恢复会话。输入框支持粘贴图片、拖拽文件、@ 引用项目文件，并提供引擎用量监控与完成通知。推荐运行于 Windows 11 + WSL 或 PowerShell 7。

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

- 一键切换多引擎（Codex/Claude/Gemini/Antigravity CLI/Grok Build 及自定义引擎）
- 基于 Git Worktree 的 agent 并行工作流（创建→运行→合并→清理）
- 跨引擎历史中心：只读增量索引、全文搜索、Markdown 渲染、一键恢复会话
- 图形化输入框：粘贴图片/拖拽文件/@项目文件引用

## 适用场景

- 在多个项目下并行运行多个编码 agent 并集中管理任务
- 统一浏览和恢复散落在各 CLI 中的历史会话
- 在同一界面内审查 agent 代码改动并完成提交推送

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: > A "Unified Workbench" crafted for **AI Coding Agents** — switch between **Codex / Claude / Gemini / Antigravity C
> L22: 1. **Unified Multi-Engine Workbench (Codex / Claude / Gemini / Antigravity CLI / Grok Build / Terminal + Custom)**

## 星数曲线

```mermaid
xychart-beta
    title "lulu-sk/CodexFlow 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-15", "2026-12-24", "2026-12-26"]
    y-axis "stars" 83 --> 86
    line [85, 84, 85, 84, 84]
```

2026-11-27 85 → 2026-12-26 84（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1138044423b0` · [字段定义](../../DATASET.md)*
