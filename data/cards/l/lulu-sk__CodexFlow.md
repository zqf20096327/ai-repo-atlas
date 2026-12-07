# lulu-sk/CodexFlow

⭐ 84 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/lulu-sk/CodexFlow) · [官网](https://github.com/lulu-sk/CodexFlow/releases/latest) · 个人维护 · 中文 README

**给开发者的 AI 编码 agent 统一桌面工作台**

基于 Electron + React 的桌面工作台，把 Codex / Claude / Gemini / Antigravity CLI / Grok Build 等多个 AI 编码 CLI 集中在同一界面：按项目目录组织会话，通过 Git Worktree 并行运行任务，跨引擎只读索引并检索历史会话（Markdown 渲染、搜索、一键恢复），提供增强输入框（贴图/拖拽文件/@项目文件）。要求本机已安装至少一个 agent CLI；推荐 Windows 11 + WSL 环境，提供安装包下载或本地构建。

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

- 一键切换多引擎并支持自定义引擎启动命令
- 跨引擎历史中心：增量索引、全文搜索、一键恢复会话
- Git Worktree 并行任务流与完整 Git 面板（diff 审阅、提交、推送）
- 增强输入框：贴图/拖拽文件/@ 快速引用与定时消息

## 适用场景

- 在同一界面切换使用多个 AI 编码 CLI 并按项目管理会话
- 用 Git Worktree 同时并行运行多个 agent 任务
- 检索和恢复跨引擎的历史对话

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
    x-axis ["2026-11-07", "2026-11-12", "2026-12-03", "2026-12-07"]
    y-axis "stars" 83 --> 87
    line [86, 85, 84, 84]
```

2026-11-07 86 → 2026-12-07 84（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `94e07093f486` · [字段定义](../../DATASET.md)*
