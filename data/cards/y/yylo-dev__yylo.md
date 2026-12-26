# yylo-dev/yylo

⭐ 69 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yylo-dev/yylo) · [官网](https://yylo.dev) · 组织维护

**面向开发者的编码 Agent 编排 CLI，统一接入多个官方后端**

YYLO 是一个终端/浏览器双入口的 coding-agent 编排 CLI（npm 包 @yylo/cli），把执行委托给用户自选并自备订阅的官方后端（Pi、Antigravity、Claude Code、Codex CLI），并配套 Workflows（内联循环与 YAML 工作流）、YYLO Web 本地界面、YYLO Ledger（Git 原生的任务/工作流存储）等组件。依赖 Node.js 20.10+、npm、Git；各后端需自行安装官方 CLI 并登录。附 shell 补全、任务 worktree 合并等开发流程支持。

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

- 一个 CLI/Web 界面切换 Pi、Antigravity、Claude Code、Codex 四种后端
- 内联循环与 YAML 工作流，可串联多后端与 shell 检查步骤
- YYLO Ledger：Git 原生的任务、wiki、工作流存储，提示词可用 ##ID 注入上下文
- Simple/Advanced 两种工作区模式，Advanced 提供隔离 worktree 与确定性 Git 合并

## 适用场景

- 在同一终端界面切换使用多种编码 Agent 而不绑定单一厂商
- 用循环/YAML 工作流把多步 Agent 任务与测试串联成可重复流水线
- 把任务、决策与自动化流程以 Git 仓库形式自托管管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An open-source Agent Harness with your choice of official coding-agent backends — without vendor lock-in.**
> L64: YYLO delegates execution to each provider's official backend CLI/runtime. Install and sign in with the official too
> L70: |**Claude Code**|`yylo claude`|Runs your installed official Claude Code CLI with your subscription/auth.|

## 星数曲线

```mermaid
xychart-beta
    title "yylo-dev/yylo 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 68 --> 70
    line [69, 69]
```

2026-11-27 69 → 2026-12-26 69（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `dbd640d8c9b4` · [字段定义](../../DATASET.md)*
