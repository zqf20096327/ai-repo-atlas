# LispMachineLab/lispm

⭐ 79 · Emacs Lisp · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/LispMachineLab/lispm) · [官网](https://lispm.ai/agent/) · 组织维护

**在 GNU Emacs 内运行 AI agent 的 Elisp 框架与桌面环境**

基于 GNU Emacs 的 AI agent 框架：agent 对话即 Org 文档并作为模型上下文，工具为 Elisp 函数，审批用 TODO 状态，记忆存于 git 管理的 Org 文件，agent 可通过钩子唤醒并互相委派，支持 MCP 工具与多 agent 总线。仓库分 SDK/Runtime/Agent/Desktop/Builtin 五层，各层可在 =emacs -Q= 下独立测试；外部应用经 App Store 安装。需要 Emacs 30.1+；macOS 提供 Apple Silicon 安装脚本，Linux 支持 Debian/Ubuntu。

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

- Org 文档即对话与上下文，Elisp 函数即工具，TODO 状态即审批
- git 管理的 Org 文件作为 agent 记忆，支持多 agent 总线与委派
- 五层模块化架构（SDK/Runtime/Agent/Desktop/Builtin），可独立编译测试
- 通过 OPENAI_API_KEY 或 ANTHROPIC_API_KEY 环境变量即开即用

## 适用场景

- 在 Emacs 中以对话方式让 agent 修复代码与测试
- 用 Org 文件集中查看各 agent 状态、待审批项与 token 用量
- 基于 lispm-sdk 构建运行于 LispM Desktop 的 Emacs 应用

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: *LispM is an AI agent harness and classic-style desktop built on GNU Emacs and the ideas of the Lisp Machine, fifty 
> L9: AI agents run inside Emacs rather than beside it. You chat with an agent as in Claude Code; underneath, the conversa
> L23: |*Agent*|=agent/=|=lispm-agent=: Emacs-native coding agents, Org transcripts, tools, MCP, skills, and roster|[[file

## 星数曲线

```mermaid
xychart-beta
    title "LispMachineLab/lispm 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 4 --> 85
    line [10, 11, 34, 59, 68, 74, 79]
```

2026-12-14 10 → 2026-12-22 79（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6237954d6fa7` · [字段定义](../../DATASET.md)*
