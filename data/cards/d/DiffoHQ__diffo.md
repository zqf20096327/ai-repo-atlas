# DiffoHQ/diffo

⭐ 54 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/DiffoHQ/diffo) · [官网](https://diffo.io) · 组织维护

**面向 Claude Code/Codex/Cursor 的实时本地代码评审工具**

以 Agent Skill 形式接入既有编码代理会话的本地 diff 评审查看器：用户输入 /diffo 后，代理按重要性分层组织变更，评审者在行内提问，写出该代码的代理在会话中回答或直接修复，修复落到正在阅读的 diff 中。还支持把 GitHub PR 检出到独立 worktree 评审并回传 GitHub，可加入多个评审代理作为子代理。单进程绑定 loopback 运行，无账号无云端无模型 API，仅上报两类可关闭的匿名事件。需 Node ≥24 与 git，PR 评审需 GitHub CLI 登录。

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

- 行内评论直达写代码的代理，回答与修复落回 diff
- 按 Importance 分层读取大变更，只读关键路径
- 可加入多个评审代理（General/Security/AI slop 等）作为子代理
- 单进程本地运行：无账号、无云端、无模型 API

## 适用场景

- 在代理提交前对刚生成的改动做分层评审
- 审阅大型 PR 时只读决定性的文件路径
- 对 PR 行内提问让代理跑测试并给出证据后回传 GitHub

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L138: One process on your machine, bound to loopback: no account, no cloud, and no model API.
> L141: of its own; the one you're already talking to stays attached through the `diffo` CLI, so
> L162: Everything in this repository is the core, and the core stays Apache-2.0: local review, the

## 星数曲线

```mermaid
xychart-beta
    title "DiffoHQ/diffo 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-07"]
    y-axis "stars" 40 --> 55
    line [41, 43, 44, 45, 48, 49, 50, 52, 53, 54, 54]
```

2026-11-07 41 → 2026-12-07 54（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1315a2f0139a` · [字段定义](../../DATASET.md)*
