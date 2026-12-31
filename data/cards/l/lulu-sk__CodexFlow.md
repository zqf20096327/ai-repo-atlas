# lulu-sk/CodexFlow

⭐ 84 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/lulu-sk/CodexFlow) · [官网](https://github.com/lulu-sk/CodexFlow/releases/latest) · 个人维护 · 中文 README

**Windows/WSL 下 AI 编码 CLI 的统一桌面工作台**

基于 Electron+React+xterm/node-pty 构建的桌面应用，将 Codex/Claude/Gemini/Antigravity CLI/Grok Build 等编码代理 CLI 聚合在同一界面：按项目目录组织会话，通过 Git Worktree 并行运行多任务，提供跨引擎的历史索引/搜索/一键续聊、完整 Git 面板（diff 审查/提交/推送），以及支持粘贴图片、拖拽文件、@引用的图形化输入框。引擎可配置启动命令与执行环境（WSL/PowerShell/CMD），支持 AI 互相协作和控制本应用（默认需授权）。通过 Releases 下载便携版运行，或 npm 构建开发。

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

- 一键切换多引擎（Codex/Claude/Gemini/Antigravity CLI/Grok Build/自定义）
- Git Worktree 并行工作流与并发进度面板
- 跨引擎只读历史索引：摘要/全文搜索、Markdown 渲染、一键续会话
- AI 可互问/交接任务并受授权控制 CodexFlow 本体

## 适用场景

- 在多个 AI 编码 CLI 之间切换并按项目管理会话
- 用 Git worktree 让多个 agent 并行开发不同任务
- 统一浏览、搜索和恢复各引擎的历史对话
- 图形化输入框增强 CLI 提示词编写效率

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: > A "Unified Workbench" crafted for **AI Coding Agents** — switch between **Codex / Claude / Gemini / Antigravity C
> L16: - **Project Structure**: **UI Host with a Minimal Terminal Bridge** (Electron + React + Vite + node-pty + xterm).

## 星数曲线

```mermaid
xychart-beta
    title "lulu-sk/CodexFlow 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-15", "2026-12-24", "2026-12-31"]
    y-axis "stars" 83 --> 86
    line [85, 84, 85, 84, 84]
```

2026-12-02 85 → 2026-12-31 84（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ee0b5e54b5f6` · [字段定义](../../DATASET.md)*
