# Amcrumbs/research-for-me

⭐ 10 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Amcrumbs/research-for-me) · 个人维护 · 中文 README

**给 Claude Code/Codex 编码代理用的实现方案调研技能与知识库**

一个安装到 Claude Code、Codex 等 agent 的 skill：在编码代理实现非平凡功能前，从官方文档、成熟项目代码、故障报告与近期变更四个视角检索行业做法，输出包含机制、DDL、测试与 PR 顺序的设计稿。所有结论写入纯 Markdown 知识库，每条声明附原文引用，由 kb.py check 脚本重新打开来源核验，条目带 verified_at/review_by 与 draft→used→trusted→stale 生命周期，支持增量刷新。要求 Python 3.8+（仅标准库），代码与故障视角可选依赖 GitHub CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四视角检索：官方文档、真实代码（gh search code）、故障报告、版本相关变更
- kb.py check 逐条重新打开来源核验引用原文，并检查条件遗漏
- 纯 Markdown 知识库带过期周期与增量刷新（仅研究上次核验后的变化）
- gatherer 子代理运行在廉价模型上，单代理 20 次工具调用预算

## 适用场景

- 给支付、鉴权、上传、并发等功能找经过验证的实现方案
- 团队共享一份可提交到仓库、可在 PR 中评审的研究知识库
- 编码代理写关键功能前自动触发调研而非仅凭记忆生成

## 场景标签

`编码 Agent` `科研工具` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L5: Agent Skill
> L12: **research-for-me** is an agent skill for **Claude Code** and **Codex**. Before your coding agent builds a non-triv
> L14: Everything it learns goes into a **plain-Markdown knowledge base** that you and your agents can both read. Every cl

## 星数曲线

```mermaid
xychart-beta
    title "Amcrumbs/research-for-me 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b71990cf0cc4` · [字段定义](../../DATASET.md)*
