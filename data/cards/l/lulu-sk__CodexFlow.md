# lulu-sk/CodexFlow

⭐ 85 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/lulu-sk/CodexFlow) · [官网](https://github.com/lulu-sk/CodexFlow/releases/latest) · 个人维护 · 中文 README

**给 AI coding agent 用户的桌面统一工作台：多引擎切换与会话管理**

基于 Electron + React 的桌面应用，把 Codex/Claude/Gemini/Antigravity CLI/Grok Build 等命令行编码代理集成到一个图形界面：按项目目录组织会话，通过 Git Worktree 并行运行多代理任务，提供 Git 面板完成 diff 审查与提交，跨引擎只读索引并检索历史会话，输入框支持粘贴图片、拖拽文件与 @ 引用。面向 Windows 11 + WSL / PowerShell 7 环境，提供 Releases 安装包，可从源码构建。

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

- 一键切换多引擎（Codex/Claude/Gemini/Antigravity CLI/Grok Build/自定义），支持用量监控与完成通知
- 跨引擎历史中心：按项目聚合、摘要与全文搜索、Markdown 渲染、一键恢复会话
- Git Worktree 并行工作流：创建→运行→合并→清理，支持并发进度面板与回滚
- GUI 输入框：粘贴图片、拖拽文件、@ 引用项目文件/规则、全屏编写长提示词

## 适用场景

- 在多个 AI coding agent 之间切换并按项目统一管理会话
- 用 Git Worktree 让多个代理并行处理不同分支任务
- 图形化浏览、检索与恢复各 CLI 引擎的历史对话
- 不离开应用完成代码审查、暂存、提交与推送

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: > A "Unified Workbench" crafted for **AI Coding Agents** — switch between **Codex / Claude / Gemini / Antigravity C
> L22: 1. **Unified Multi-Engine Workbench (Codex / Claude / Gemini / Antigravity CLI / Grok Build / Terminal + Custom)**
> L27:  Read-only incremental indexing of native session records across multiple engines (Codex / Claude / Gemini / Antigr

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c4a98780dff8` · [字段定义](../../DATASET.md)*
