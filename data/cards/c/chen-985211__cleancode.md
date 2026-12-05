# chen-985211/cleancode

⭐ 117 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/chen-985211/cleancode) · 个人维护 · 中文 README

**人机协作的画布式 ADE：在统一画布上编排多个编码 Agent**

一个画布式 Agentic Development Environment（ADE），将 Agents、终端与项目工作空间放到同一画布上：画布布局（堆叠/展开/网格）、33 个编码 Agent CLI 的启动配置与自动检测、通过 CleanCode MCP 让 Agent 操作画布/创建 Agent/分配任务、基于 Git worktree 的分支工作空间并行开发、GitHub Issue 关联的分支、按依赖运行的自动化工作流、端口管理与模板复用。桌面版覆盖 macOS/Windows/Linux，未签名需手动移除 quarantine；源码运行需 Node.js >= 24 与 pnpm >= 10。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 33 个编码 Agent CLI 启动配置，自动检测本机已安装工具
- CleanCode MCP 让 Agent 操作画布、构建工作流、创建 Agent 并分配任务
- Git worktree 分支工作空间：每分支独立画布、终端与 Agent 会话
- 终端命令/脚本/非交互 AI CLI 按依赖串联的自动化工作流

## 适用场景

- 在一张画布上同时管理多个编码 Agent 与终端任务
- 用 Git 分支工作空间并行推进多项改动
- 把 Issue 链接到分支工作空间做 Issue 驱动开发
- 把常用终端与工作流保存为模板一键执行

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L34: **CleanCode is a canvas ADE (Agentic Development Environment) for human–AI collaboration.** It brings Agents, termi
> L46: - 🤖 **Multiple Agents**: Use 33 Agent CLIs, including Codex and Claude Code, with notifications from some tools whe
> L47: - 🤝 **Native Agent Collaboration**: Use CleanCode MCP to let Agents operate the canvas, build workflows, create oth

## 星数曲线

```mermaid
xychart-beta
    title "chen-985211/cleancode 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 91 --> 119
    line [109, 93, 112, 113, 114, 115, 116, 117, 117]
```

2026-11-02 109 → 2026-12-05 117（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b0b3421187ba` · [字段定义](../../DATASET.md)*
