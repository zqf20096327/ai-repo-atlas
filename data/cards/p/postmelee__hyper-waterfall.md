# postmelee/hyper-waterfall

⭐ 81 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/postmelee/hyper-waterfall) · 个人维护

**给 AI 编码工作流的方法论：把会话上下文沉淀为可恢复的项目记忆**

Hyper-Waterfall 是一套人主导的 AI 编码工作流方法论：将临时会话中的意图、范围、计划、决策与验证证据定期沉淀为 Issue、计划文档、Stage 报告、commit、PR 等结构化项目工件，供新会话、agent 或贡献者从文档基线恢复上下文继续工作。推荐 1 Issue = 1 Task = 1 Branch = 1 Session 的小会话单元，源码改动前设人工审批门。通过向 AI 编码工具发送提示词或 npx/Homebrew CLI 完成 adoption，支持 en/ko/zh-CN 三种 locale，假定仓库使用 GitHub Issue、branch、PR 流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 把会话上下文蒸馏为 Issue、计划、Stage 报告、commit、PR 等持久项目工件
- 源码修改前设人工审批门，保留方向、架构与质量决策权
- 支持 Codex、Claude Code、Gemini CLI 等多个 AI 编码 agent 共用同一流程
- 提供 npx 与 Homebrew 两种 CLI 安装/检查途径，支持 en/ko/zh-CN locale

## 适用场景

- 跨多天、多会话、多 agent 或多贡献者延续的源码开发任务
- 让 AI 编码工具改代码但人保留范围与质量审批权
- PR 审查时需要看到改动原因与验证证据
- 新会话或新贡献者仅凭项目工件即可接手继续开发

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Hyper-Waterfall is a **human-governed AI coding workflow** that distills ephemeral session context into persistent 
> L95: > Hyper-Waterfall lets anyone apply the method to a GitHub repository and makes multiple AI coding agents, includin
> L81: npx hyper-waterfall@0.4.0 init --repo . --locale en --dry-run

## 星数曲线

```mermaid
xychart-beta
    title "postmelee/hyper-waterfall 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-09", "2026-12-22"]
    y-axis "stars" 80 --> 83
    line [81, 82, 81, 81]
```

2026-11-23 81 → 2026-12-22 81（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dab1a1a46efd` · [字段定义](../../DATASET.md)*
