# DiffoHQ/diffo

⭐ 60 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/DiffoHQ/diffo) · [官网](https://diffo.io) · 组织维护

**给开发者审查 AI agent 所写代码的本地实时 diff 评审工具**

本地运行的 diff 查看与代码评审工具：让 Claude Code、Codex、Cursor 等 agent 把改动按阅读顺序分成 layers 呈现，评审者在任意行提问后，写代码的 agent 在线程中回答或直接修复，修复实时更新到正在阅读的 diff。支持将 GitHub PR 检出到独立 worktree 评审并把结果回传 GitHub，可添加 reviewer agent 子会话做安全/测试等专项检查。要求 Node >= 24 与 git，本机运行、无需账号或云服务。核心以 Apache-2.0 开源，托管团队版在规划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 行级评论直达写代码的 agent，回答与修复进入当前 diff 线程
- 按 Importance 分层，只读决定性路径，其余折叠
- PR 检出到独立 worktree，评审结果回传 GitHub，私有提问不出本机
- 可启动多个 reviewer agent 子会话分类检查改动

## 适用场景

- agent 写完大段代码后，我按层次快速读完关键路径再提交
- 对 agent 改动有疑问时在行内直接追问并让它修复
- 评审他人 PR 时让 agent 在旁边跑测试、回答证据性问题

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: # Diffo: live code review for code Claude Code, Codex and Cursor wrote
> L132: Diffo isn't an AI reviewer. It doesn't grade your diff or leave generated nitpicks: you
> L146: One process on your machine, bound to loopback: no account, no cloud, and no model API.

## 星数曲线

```mermaid
xychart-beta
    title "DiffoHQ/diffo 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-15", "2026-12-19", "2026-12-20"]
    y-axis "stars" 47 --> 61
    line [48, 49, 50, 52, 53, 54, 56, 57, 60, 60]
```

2026-11-21 48 → 2026-12-20 60（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f86693258c79` · [字段定义](../../DATASET.md)*
