# lulu-sk/CodexFlow

⭐ 85 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/lulu-sk/CodexFlow) · [官网](https://github.com/lulu-sk/CodexFlow/releases/latest) · 个人维护 · 中文 README

**统一桌面工作台：按项目管理多个 AI 编码 CLI 会话**

基于 Electron + React 的桌面 GUI（UI Host + 最小终端桥，node-pty/xterm），为 Codex/Claude/Gemini/Antigravity CLI/Grok Build 等编码代理 CLI 提供统一入口：顶栏一键切换引擎、按项目目录聚合会话与历史（只读增量索引、Markdown 渲染、全文搜索）、Git worktree 并行运行多任务、完整 Git 面板完成审查到提交，并增强输入框（贴图/拖文件/@引用/全屏编排）。要求本机至少可运行一个编码代理 CLI；推荐 Windows 11 + WSL 或 PowerShell 7。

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

- 一键切换多引擎（含自定义启动命令与 WSL/PowerShell/CMD 执行环境）
- 跨引擎历史中心：只读增量索引、摘要与全文搜索、Markdown 渲染
- Git worktree 并行工作流：创建→运行→合并→清理闭环
- GUI 输入框支持贴图、拖拽文件、@项目文件与定时消息

## 适用场景

- 在同一界面管理多个项目的 AI 编码 CLI 会话
- 用 Git worktree 并行跑多个代理任务再合并结果
- 搜索并一键恢复历史对话
- 在图形面板里审查代理改动并提交推送

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: > A "Unified Workbench" crafted for **AI Coding Agents** — switch between **Codex / Claude / Gemini / Antigravity C
> L23:  Switch engines instantly via the top bar. Built-in engines support **usage monitoring** and **completion notificat
> L65: - At least one AI Programming Agent CLI runnable in WSL or PowerShell (for example `codex`, `claude`, `gemini`, `ag

## 星数曲线

```mermaid
xychart-beta
    title "lulu-sk/CodexFlow 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-03", "2026-12-15", "2026-12-19"]
    y-axis "stars" 83 --> 86
    line [85, 84, 85, 85]
```

2026-11-20 85 → 2026-12-19 85（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `2ed8551a9a96` · [字段定义](../../DATASET.md)*
