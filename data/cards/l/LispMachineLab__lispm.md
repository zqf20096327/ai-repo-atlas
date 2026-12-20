# LispMachineLab/lispm

⭐ 68 · Emacs Lisp · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/LispMachineLab/lispm) · [官网](https://lispm.ai/agent/) · 组织维护

**在 GNU Emacs 内运行 AI coding agent 的框架与桌面**

LispM 是构建在 GNU Emacs 之上的 AI agent harness 与桌面环境：agent 对话以 Org 文档形式存在并兼作模型上下文，工具为 Elisp 函数，审批通过 TODO 状态实现，记忆存放在 git 管理的 Org 文件中，agent 可由 hook 唤醒并相互委托。仓库分为 SDK、Runtime、Agent、Desktop、Builtin 五层，每层可在纯 emacs -Q 下独立测试。提供 macOS（Apple Silicon）与 Debian/Ubuntu 的安装脚本，也可在已有 Emacs 30.1+ 配置中按层加载；模型后端通过环境变量或 Control Panels 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 对话即 Org 文档，同时充当模型上下文
- 工具为 Elisp 函数，审批用 TODO 状态、记忆用 git 下的 Org 文件
- 五层架构（SDK/Runtime/Agent/Desktop/Builtin）可独立加载与测试
- 外部应用经 LispM Desktop 的 App Store 安装

## 适用场景

- 在 Emacs 环境中运行 coding agent 修复代码
- 以 Org 文档形式留存和查阅 agent 对话记录
- 通过 hook 与互相委托编排多个 agent 协作

## 场景标签

`编码 Agent` `Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: *LispM is an AI agent harness and classic-style desktop built on GNU Emacs and the ideas of the Lisp Machine, fifty 
> L9: AI agents run inside Emacs rather than beside it. You chat with an agent as in Claude Code; underneath, the conversa
> L23: |*Agent*|=agent/=|=lispm-agent=: Emacs-native coding agents, Org transcripts, tools, MCP, skills, and roster|[[file

## 星数曲线

```mermaid
xychart-beta
    title "LispMachineLab/lispm 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 5 --> 73
    line [10, 11, 34, 59, 68]
```

2026-12-14 10 → 2026-12-20 68（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6b830b62ea4a` · [字段定义](../../DATASET.md)*
