# DiffoHQ/diffo

⭐ 54 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/DiffoHQ/diffo) · [官网](https://diffo.io) · 组织维护

**本地分层阅读 agent 代码并在线提问的代码评审工具**

Diffo 是一个本地运行的代码评审工具：把 agent 写出的变更整理为分层阅读计划（可按 Importance 只保留关键路径），评审者在任意行提问，原 agent 在线程中作答并直接修改，diff 随阅读实时更新。支持在提交前评审未提交代码、review 分支差异，或将 GitHub PR 检出到独立 worktree 并把评审回传 GitHub；可加入多个评审 agent 作为子代理。运行需 Node ≥24 与 git，本机进程绑定 loopback，不调用模型 API；PR 评审需 GitHub CLI 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 变更按阅读顺序分层，可按 Importance 只评审关键路径
- 行内提问由写代码的 agent 在线程中回答并修改，区分 Question 与 Change
- 可添加多个专项评审 agent（Security、Blast radius 等）作为子代理
- PR 检出到独立 worktree，评审草稿回传 GitHub，私有提问不出本机

## 适用场景

- 在 agent 写完代码、提交前进行人工评审
- 阅读上万行的大型 PR 时只读关键路径
- 评审 GitHub PR 时就地向 agent 追问并运行测试取证

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Ask your agent for a review. You get the change in **layers**, in the order it should be
> L120: Diffo isn't an AI reviewer. It doesn't grade your diff or leave generated nitpicks: you
> L134: One process on your machine, bound to loopback: no account, no cloud, and no model API.

## 星数曲线

```mermaid
xychart-beta
    title "DiffoHQ/diffo 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 40 --> 55
    line [42, 41, 43, 44, 45, 48, 49, 50, 52, 53, 54, 54]
```

2026-11-02 42 → 2026-12-05 54（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `27ed44437129` · [字段定义](../../DATASET.md)*
