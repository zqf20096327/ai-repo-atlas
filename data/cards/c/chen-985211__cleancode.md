# chen-985211/cleancode

⭐ 119 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/chen-985211/cleancode) · 个人维护 · 中文 README

**多 AI 编码 Agent 协作的桌面画布工作区**

一个桌面端 Agentic Development Environment（ADE）：在同一画布上运行 Codex、Claude Code 等 33 种命令行编码 Agent、本地终端与 Git 工作区。提供图到源码的跳转、双 Agent 实现与审查协作、待办与 GitHub Issues 关联工作区、Git worktree 并行改动、终端命令保存为可复用工作流等机制。Agent 通过 CleanCode MCP 可画图、建工作流、管理待办、互相委派任务。安装包需校验 SHA-256；GitHub Issues 集成依赖本机安装并登录 GitHub CLI（gh）。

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

- 检测本机已装的 33 种 CLI 编码 Agent，任意 CLI Agent 也可在终端直接运行
- CleanCode MCP 使 Agent 可画图、建工作流、管理待办并委派任务给其他 Agent
- 图节点点击文件名跳转编辑器源码，支持 Explore/Ask Agent
- Git worktree 并行工作区，各画布独立终端与 Agent 会话

## 适用场景

- 让一个 Agent 实现功能、另一个 Agent 审查未提交改动
- 把安装依赖、启动前后端、跑测试的命令编排成工作流模板
- 从待办卡片或 GitHub Issue 直接创建分支工作区
- 让 Agent 画出项目调用链图并跳转到源码阅读

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L34: CleanCode is a desktop app that brings coding agents like Codex and Claude Code, local terminals, and Git workspace
> L200: CleanCode is a canvas-based Agentic Development Environment (ADE). An agent can find the right tools, work out the
> L157: CleanCode is built on terminals and includes launch configurations for **33 Coding Agents**, with automatic detect

## 星数曲线

```mermaid
xychart-beta
    title "chen-985211/cleancode 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-18", "2026-12-20"]
    y-axis "stars" 113 --> 120
    line [114, 115, 116, 117, 119, 119]
```

2026-11-21 114 → 2026-12-20 119（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6af8bc04f9bb` · [字段定义](../../DATASET.md)*
