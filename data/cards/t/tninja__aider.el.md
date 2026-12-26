# tninja/aider.el

⭐ 687 · Emacs Lisp · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/tninja/aider.el) · 个人维护 · 中文 README

**Emacs 内的 Aider AI 结对编程界面**

为终端 AI 结对编程工具 Aider 提供轻量 Emacs UI 的 Elisp 包：通过 transient 菜单管理按 git 仓库隔离的 comint 会话，提供文件添加/移除、注释驱动代码修改、单元测试生成、TDD 与重构工作流、diff 拉取与代码审查、Flycheck 错误自动修复、代码阅读问答、软件规划讨论等功能。安装依赖 Emacs >= 26.1、Aider CLI 及 Transient/Magit/Markdown-mode，通过 MELPA 安装；aider-args 直接透传给 aider CLI，可复用 ~/.aider.conf.yml。README 声明因 Aider 停止更新，本包开发也已停止，继任项目为 ai-code-interface.el。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 git 仓库隔离的多 Aider 会话管理（comint 实现）
- AI 辅助敏捷开发流程：TDD、重构、遗留代码处理
- diff 拉取与 AI 代码审查、git blame/log 演进分析
- aider-args 直接透传 aider CLI，与 ~/.aider.conf.yml 共享配置

## 适用场景

- 在 Emacs 内以对话方式完成代码修改、测试生成与重构
- 对暂存区、分支或提交进行 AI 代码审查
- 阅读与理解陌生代码库并做软件规划讨论

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Aider is no longer actively updated, so development on aider.el has also stopped for a while. Its successor is [[htt
> L32: - aider.el provides a lightweight Emacs UI for Aider—minimizing setup and, after eight months of development, now o
> L95: - *aider-args just passed directly to aider CLI*, [[https://aider.chat/docs/config/options.html][aider options refe

## 星数曲线

```mermaid
xychart-beta
    title "tninja/aider.el 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-26"]
    y-axis "stars" 685 --> 689
    line [688, 687, 686, 687, 687]
```

2026-11-27 688 → 2026-12-26 687（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8404838a5064` · [字段定义](../../DATASET.md)*
