# Frees0u1/apm

⭐ 4 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Frees0u1/apm) · 个人维护 · 中文 README

**AI 编码 agent 编排器：把 GitHub issue 推到已合并 PR**

APM（Agent Program Manager）是一个面向 AI 编码 agent 的开源编排器，支持 Claude Code、Codex、CodeBuddy Code、Antigravity CLI、OpenCode、Muse 及自定义 CLI。它从 GitHub 读取 issue，经计划、实现、测试、审查、验证的流水线驱动多个 agent 并行工作，本地测试、独立审查、verifier 检查与 GitHub CI 构成质量门禁，仅用户批准的提交可合并。目前引擎与看板运行在 Paseo 内，计划推出独立版本；依赖 Node.js 22.6+、Git、GitHub CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 agent 并行流水线：队列、分发、实现、审查验证、审批合并
- 配额耗尽时工作转移到另一账号，仓库称 24 小时合并 51 个 PR
- agent 无法自行推送 main 或合并，权限按角色受限
- 看板展示全部仓库进度、决策请求与交付/成本统计

## 适用场景

- 一人管理多个 AI agent 同时处理 GitHub issue 到合并
- 用现有多个订阅账号提高 agent 并行吞吐
- 要求每次代码变更经独立审查与验证后才合并

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: **One person, one AI engineering team.** APM (Agent Program Manager) is an open-source orchestrator for AI coding ag
> L12: > **APM runs inside Paseo today.** The APM engine and board run in Paseo.[^paseo]

## 星数曲线

```mermaid
xychart-beta
    title "Frees0u1/apm 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2026-12-30 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1c290e0c6207` · [字段定义](../../DATASET.md)*
