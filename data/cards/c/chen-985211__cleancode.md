# chen-985211/cleancode

⭐ 121 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/chen-985211/cleancode) · 个人维护 · 中文 README

**在画布上并行运行多个编程 Agent 的桌面开发环境**

CleanCode 是一个桌面应用（ADE），将 Codex、Claude Code 等 11 种命令行编程 Agent、本地终端与 Git 工作区放在同一画布上。Agent 通过内置 MCP 工具可在画布上绘制调用链图并链接源码，可委派实现与评审、管理项目待办、从 GitHub Issues 创建工作区、用 Git worktree 并行处理多项改动，并将终端命令编排为可保存的工作流。提供 macOS/Windows/Linux 安装包，无需 Node.js；源码构建需 Git、Node.js 24+ 与 pnpm 10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 11 种命令行编程 Agent 的自动检测与启动（Codex/Claude Code/OpenCode/Pi/Hermes 等）
- CleanCode MCP 使 Agent 可画图、编排工作流、管理待办并互相委派任务
- Git worktree 分工作区并行改动，含源码暂存对比与提交历史/分支图
- 终端命令编排为可保存、快捷键运行的工作流模板

## 适用场景

- 让一个 Agent 实现功能、另一个 Agent 评审变更
- 从架构图节点跳转到源码定位函数实现
- 把装依赖、起服务、跑测试的命令编排成可复用工作流
- 从 GitHub Issues 或待办卡片创建分支工作区

## 场景标签

`编码 Agent` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L15:  Build software with multiple AI agents on one canvas.
> L34: CleanCode is a desktop app that brings coding agents like Codex and Claude Code, local terminals, and Git workspace
> L178: CleanCode is a canvas-based Agentic Development Environment (ADE). An agent can find the right tools, work out the

## 星数曲线

```mermaid
xychart-beta
    title "chen-985211/cleancode 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-18", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 115 --> 122
    line [116, 117, 119, 120, 121, 121]
```

2026-12-03 116 → 2027-01-01 121（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `410c6a9383ee` · [字段定义](../../DATASET.md)*
