# lulu-sk/CodexFlow

⭐ 84 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/lulu-sk/CodexFlow) · [官网](https://github.com/lulu-sk/CodexFlow/releases/latest) · 个人维护 · 中文 README

**给 AI 编码 CLI 用户的统一桌面工作台**

基于 Electron + React 的桌面应用，为 Codex / Claude / Gemini / Antigravity CLI / Grok Build 等编码代理提供统一界面：按项目目录组织会话，顶部栏一键切换引擎并各自配置启动命令与执行环境（WSL/PowerShell/CMD），跨引擎只读索引并检索历史会话，支持 Git Worktree 并行任务与创建-运行-合并-清理流程，内置 Git 面板完成 diff 审查与提交，输入框支持粘贴图片、拖拽文件、@引用与全屏编辑。Windows 安装包发布，源码需 Node.js 22.12+ 构建。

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

- 一键切换多引擎工作台，支持自定义引擎与执行环境
- 跨引擎历史中心：索引、搜索、Markdown 渲染、一键恢复会话
- Git Worktree 并行任务流与完整 Git 审查/提交面板
- 输入增强：粘贴图片、拖拽文件、@项目文件引用、草稿暂存

## 适用场景

- 在同一界面管理多个 AI 编码 CLI 的会话与历史
- 用 Git worktree 同时并行运行多个代理任务后合并结果
- 在图形界面中审查并提交代理生成的代码改动

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: > A "Unified Workbench" crafted for **AI Coding Agents** — switch between **Codex / Claude / Gemini / Antigravity C
> L16: - **Project Structure**: **UI Host with a Minimal Terminal Bridge** (Electron + React + Vite + node-pty + xterm).

## 星数曲线

```mermaid
xychart-beta
    title "lulu-sk/CodexFlow 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-15", "2026-12-24", "2026-12-29"]
    y-axis "stars" 83 --> 86
    line [85, 84, 85, 84, 84]
```

2026-11-30 85 → 2026-12-29 84（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bc8473e6f25d` · [字段定义](../../DATASET.md)*
