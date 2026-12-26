# LispMachineLab/lispm

⭐ 92 · Emacs Lisp · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/LispMachineLab/lispm) · [官网](https://lispm.ai/) · 组织维护

**在 Emacs 内运行 AI coding agent 的伞形框架与桌面**

LispM 是构建在 GNU Emacs 之上的 AI agent harness 与经典风格桌面，本仓库为顶层伞形仓库与发布清单（components.eld），各层拆分为独立子仓库：lispm-desktop 提供桌面外壳与 install.sh，lispm-agent 提供 Emacs 原生 coding agent、Org 记录、MCP/ACP 与技能，lispm-kernel 提供后台 SBCL worker 与网络/安全运行时层，lispm-ui 提供纯 UI SDK 与 LLM provider 层。安装方式为 macOS(Apple Silicon)/Debian/Ubuntu 的 install.sh 脚本，或在自有 Emacs 30.1+ 中加载。许可证为 AGPL-3.0-or-later。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 对话即 Org 文档，同时作为模型上下文，记忆为 git 管理的 Org 文件
- 工具为 Elisp 函数，审批用 TODO 状态，agent 通过 hooks 唤醒并相互委托
- 伞形仓库拆分 desktop/agent/kernel/ui 四个子仓库并通过 components.eld 清单管理
- 提供 lispm-store 应用安装通道（browser、mail、comfyui 等）

## 适用场景

- 在 Emacs 工作流中运行 coding agent 并保持 Org 文档形式的对话记录
- 为 Emacs 搭配经典桌面风格的工作区外壳
- 通过 MCP/ACP 接入与扩展 agent 工具和技能

## 场景标签

`编码 Agent` `Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: *LispM is an AI agent harness and classic-style desktop built on GNU Emacs and the ideas of the Lisp Machine.*
> L9: AI agents run inside Emacs rather than beside it. You chat with an agent as in Claude Code; underneath, the conversa
> L15: This repository (=LispMachineLab/lispm=) is the thin top-level umbrella and release manifest (=components.eld=). Ea

## 星数曲线

```mermaid
xychart-beta
    title "LispMachineLab/lispm 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 100
    line [10, 11, 34, 59, 68, 74, 79, 89, 92]
```

2026-12-14 10 → 2026-12-26 92（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ffe222ff0438` · [字段定义](../../DATASET.md)*
