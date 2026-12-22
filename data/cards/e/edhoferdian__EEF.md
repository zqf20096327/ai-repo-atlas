# edhoferdian/EEF

⭐ 22 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/edhoferdian/EEF) · 个人维护 · 中文 README

**为编程 agent 提供 42 个工程技能的安装生态**

面向 Claude Code 的原生技能集合，覆盖后端/前端/API 设计/安全/测试等工程环节与部署、git、代码评审等运维实践。提供四种安装方式：npm CLI（含按目标平台的 adapter）、.skill 归档手动上传、安装脚本复制到 ~/.claude/skills、以及 Claude Code 插件市场。技能为纯 Markdown，通过自动生成的 adapter 适配 Cursor、Windsurf、Cline、GitHub Copilot 等其他编程 agent，adapter 由 CI 校验同步。附带 hooks（fs-guard、skill-router、遥测）与 doctor/stats/update 子命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 42 个自包含技能，无外部 harness 依赖
- npm CLI 支持多目标安装（--target cursor/antigravity 等）与 doctor/stats/update 管理命令
- 提供 skill-router、fs-guard 等可注册 hooks
- 为 10+ 个编程 agent 生成 adapter 并由 CI 同步校验

## 适用场景

- 为 Claude Code 补充工程化技能与 hooks
- 把同一套技能规则迁移到 Cursor/Windsurf/Cline 等工具
- 通过遥测统计哪些技能从未被触发以做精简

## 场景标签

`编码 Agent` `代码审查` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A native Claude Code skill ecosystem — 42 skills covering engineering
> L175: These skills are plain Markdown with no Claude-specific syntax, so they
> L177: duplication, no drift, since every adapter is generated from `skills/` and

## 星数曲线

```mermaid
xychart-beta
    title "edhoferdian/EEF 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-23 22 → 2026-12-22 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c8713906d665` · [字段定义](../../DATASET.md)*
