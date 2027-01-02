# LispMachineLab/lispm

⭐ 122 · Emacs Lisp · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/LispMachineLab/lispm) · [官网](https://lispm.ai/) · 组织维护

**运行于 GNU Emacs 的 AI agent 工作台与经典桌面环境**

LispM 将 AI agent 运行在 Emacs 内部而非旁边：对话以 Org 文档形式充当模型上下文，工具为 Elisp 函数，审批通过 TODO 状态实现，记忆存于 git 管理的 Org 文件，agent 可由 hook 唤醒并相互委派。本仓库为顶层伞形仓库与发布清单，实际功能分布在 desktop、agent、kernel、auth、security、ui 六个组件仓库，另有 lispm-store 安装独立应用。提供 macOS、Linux、FreeBSD、Windows 及自带 Emacs 内加载五种安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话即 Org 文档，同时充当模型上下文
- 工具为 Elisp 函数，审批以 TODO 状态表示
- 记忆存于 git 管理的 Org 文件，agent 由 hook 唤醒并可互相委派
- 伞形仓库按六层组件拆分，含加密密钥库与静态安全检查层

## 适用场景

- 在 Emacs 工作流内运行编码 agent 并管理其上下文与记忆
- 需要审批流与安全检查的 agent 部署
- 搭建经典风格的桌面式编码 agent 工作区

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: *LispM is an AI agent harness and classic-style desktop built on GNU Emacs and the ideas of the Lisp Machine.*
> L9: AI agents run inside Emacs rather than beside it. You chat with an agent as in Claude Code; underneath, the conversa
> L20: |[[https://github.com/LispMachineLab/lispm-agent][lispm-agent]]|Emacs-native coding agents, Org transcripts, tools,

## 星数曲线

```mermaid
xychart-beta
    title "LispMachineLab/lispm 星数(近 13 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 128
    line [10, 11, 34, 59, 68, 74, 79, 89, 92, 93, 98, 118, 118]
```

2026-12-14 10 → 2027-01-02 118（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9bc9974502ae` · [字段定义](../../DATASET.md)*
