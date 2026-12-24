# LispMachineLab/lispm-agent

⭐ 85 · Emacs Lisp · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/LispMachineLab/lispm-agent) · [官网](https://lispm.ai/agent/) · 组织维护

**在 GNU Emacs 内运行 AI agent 的 Elisp harness 与运行时**

运行于 Emacs 内部的 agent 框架：对话本身是 org 文档并充当模型上下文，工具为 Elisp 函数，工具调用以 TODO 条目呈现并经状态变更审批，记忆是 git 管理的 org 文件，agent 由 hooks 唤醒并相互委派。支持多角色（lispm-defrole）、会话恢复、turn 级 diff 与撤销、TRAMP 远程根目录，以及全系统 LispM bar 与 LispM 终端界面。要求 Emacs 30.1+、curl 及一个 OpenAI Chat Completions 或 Anthropic Messages 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- org 文档即上下文与记录，删除子树即遗忘，:ignore: 标签停止发送
- TODO 状态审批与权限分级策略（read 自动 / write、shell、exec、web、mcp 默认询问）
- git 管理的记忆与摘要回合（episodes），每次变更一个 commit
- MCP 工具（mcp.el）与多 agent 委派总线

## 适用场景

- 在 Emacs 工作流内以聊天方式让 agent 修改项目代码并逐 turn 审批
- 用 org 文件精细控制发送给模型的上下文
- 管理多个长期运行、可跨 Emacs 重启恢复的 agent 会话
- 通过 TRAMP 让 agent 操作远程 SSH/Docker 目录中的文件

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: AI agents that run inside Emacs rather than beside it. You chat with an agent as in Claude
> L28: Emacs 30.1+, curl, and a model behind an OpenAI Chat Completions or Anthropic Messages
> L43: (use-package lispm

## 星数曲线

```mermaid
xychart-beta
    title "LispMachineLab/lispm-agent 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 93
    line [5, 82, 85]
```

2026-11-25 5 → 2026-12-24 85（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5f73721feee6` · [字段定义](../../DATASET.md)*
