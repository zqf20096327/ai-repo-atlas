# ItlaStudent/DevAgents

⭐ 15 · C · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/ItlaStudent/DevAgents) · [官网](https://4stra.dev/devagents) · 个人维护

**开源多智能体开发环境：编排多模型与外部代理协作开发**

面向 64 位 Windows 10/11 的免费开源代理式开发环境（ADE），含引擎、CLI 与 MCP server（后两者兼有 Linux beta）。提供 Direct 对话、Orchestrated 任务分发与审计、Hive 多模型并行、Best of N 方案对比、子代理委派等模式；通过预算、外部代理审计与链式账本做治理，无有效审计结论时阻止交付。外部代理可接 Codex、Claude Code、OpenCode、Gemini CLI，本地可接 Ollama。当前无公开二进制安装包，只能从源码构建（需 Zig 0.16.0 与 Node.js），图形界面仅限 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Direct / Orchestrated / Hive / Best of N / 子代理委派等多种编排模式
- 预算与治理机制：外部审计、引用检查、命令策略、链式账本
- 原生 MCP server（stdio，121 个工具）与 CLI（文件、终端、Git、计划、空间）
- Student 模式：主题图、测试、带间隔复习的笔记与导师

## 适用场景

- 让多个模型与代理并行完成并互相审计开发任务
- 通过 MCP 将文件、终端、Git 操作接入外部 IDE
- 接 Ollama 本地模型进行带权限审批的代码对话
- 阅读项目源码并生成主题化学习路线与练习

## 场景标签

`多智能体` `编码 Agent` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L13: DevAgents is a free, open-source agentic development environment for 64-bit Windows 10/11, with an engine, CLI, and
> L32: - **Direct** (default): chat with a model, read and edit the project, and run tools, with permissions and approvals
> L38: - **External agents**: use Codex, Claude Code, OpenCode, or Gemini CLI in Direct mode with live activity and an ale

## 星数曲线

```mermaid
xychart-beta
    title "ItlaStudent/DevAgents 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-10", "2026-12-28", "2026-12-29"]
    y-axis "stars" 10 --> 16
    line [11, 12, 13, 15, 15]
```

2026-11-30 11 → 2026-12-29 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b989622e297b` · [字段定义](../../DATASET.md)*
