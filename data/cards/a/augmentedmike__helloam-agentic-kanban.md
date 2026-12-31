# augmentedmike/helloam-agentic-kanban

⭐ 16 · TypeScript · 推送 2026-11-05 · [GitHub](https://github.com/augmentedmike/helloam-agentic-kanban) · [官网](https://helloam.bot) · 个人维护 · 中文 README

**给个人用户的看板式 AI agent 系统，门控执行可审计**

AM（AugmentedMe）以本地部署的个人 AI 智能体形式提供：短期上下文加长期嵌入记忆存储在本机，Kanban 状态机对任务状态转换做门控，执行循环以 Git worktree 一次性迭代进行，每个动作对应可审计的提交。提供 Mac/Linux/Windows 安装脚本，安装后构建看板并注册后台服务，通过 localhost:4220 网页访问，登录 Anthropic 账号开始使用。另提供用 Claude Code 引导初始化的 dog-fooding 流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 短期+长期嵌入记忆本地存储
- Kanban 状态机门控转换，状态变更均为 git commit
- Mac/Linux/Windows 安装脚本一键部署，网页界面 localhost:4220
- 支持 Claude Code 引导初始化流程

## 适用场景

- 在本地管理软件项目等任务并让 agent 在门控下执行
- 需要每步执行可通过 git 提交审计的 agent 工作流
- 个人事务（内容、家庭事务、研究）的看板化管理

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: AM is a digital worker that owns outcomes. It combines short + long-term memory, a Kanban state machine with gated t
> L18: - 📋 **Kanban state machine** — gated transitions, explicit task status, nothing moves implicitly
> L34: Both installers clone the repo, install all dependencies, build the board, register background services, and open `

## 星数曲线

```mermaid
xychart-beta
    title "augmentedmike/helloam-agentic-kanban 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `93c348cc49e6` · [字段定义](../../DATASET.md)*
