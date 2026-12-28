# LispMachineLab/lispm

⭐ 98 · Emacs Lisp · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/LispMachineLab/lispm) · [官网](https://lispm.ai/) · 组织维护

**基于 Emacs 的 AI agent 运行框架与经典风格桌面**

该仓库是 LispM 的顶层伞形仓库与发布清单（components.eld），按层拆分为多个子仓库：桌面外壳（窗口管理器、控制面板、App Store、Finder）、Emacs 原生 coding agent（Org 文档作为对话与上下文、Elisp 函数作为工具、TODO 状态作为审批、git 管理的 Org 文件作为记忆、hook 唤醒与互相委托）、SBCL 后台 worker 运行时层、加密密钥库、静态分析与安全检查、纯 UI SDK。通过 install.sh 一键安装，也可在自有 Emacs 30.1+ 中加载，AGPL-3.0 许可。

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

- 对话即 Org 文档：会话本身作为模型上下文，工具为 Elisp 函数
- 审批用 TODO 状态实现，记忆为 git 管理的 Org 文件
- 按层拆分的组件仓库架构（desktop/agent/kernel/auth/security/ui）
- lispm-store 提供独立应用安装（browser/mail/comfyui/remote 等）

## 适用场景

- 在 Emacs 环境中运行 coding agent 修改代码、修复测试
- 搭建经典风格桌面的 agent 工作区
- 为 agent 生态管理密钥、安全检查与工具固定

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: *LispM is an AI agent harness and classic-style desktop built on GNU Emacs and the ideas of the Lisp Machine.*
> L9: AI agents run inside Emacs rather than beside it. You chat with an agent as in Claude Code; underneath, the conversa
> L21: |[[https://github.com/LispMachineLab/lispm-kernel][lispm-kernel]]|Runtime layer: background SBCL worker, =lispm-exe

## 星数曲线

```mermaid
xychart-beta
    title "LispMachineLab/lispm 星数(近 11 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 106
    line [10, 11, 34, 59, 68, 74, 79, 89, 92, 93, 98]
```

2026-12-14 10 → 2026-12-28 98（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `752ee178caf5` · [字段定义](../../DATASET.md)*
