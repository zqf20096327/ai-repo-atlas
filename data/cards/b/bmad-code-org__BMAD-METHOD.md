# bmad-code-org/BMAD-METHOD

⭐ 55,890 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/bmad-code-org/BMAD-METHOD) · 组织维护

**给开发者的敏捷 AI 驱动开发方法：把想法变成可交付软件**

一套基于 Agent Skills 开放格式的敏捷 AI 驱动开发（AiDD）方法与技能模块集合：BMad Agent 作为总协调入口，配合专职 agent（澄清、规划、架构、构建、验证）与工作流，把决策显式化并在会话间保留上下文。通过 npx 交互式安装器装入支持 skills 的 AI 编码工具（Claude Code、Codex、Cursor 等），提供 Fast Lane（小改动直达构建）与 Full Depth（规格/UX/架构/工单）两种路径，模块可自定义且随更新保留。要求 Node.js 22+、uv、Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 35,154 位贡献者
- 涨星:近 1 天 **+56**(自 20261016 起算)
- 安装:npm 包 `bmad-method` 月下载 76,157

## 能力要点

- BMad Agent 作为统一入口协调安装、更新与工作流调度
- 基于开放 Agent Skills 格式，可与第三方技能并存
- 官方可选模块：Toolsmith、Founder、Creative、TEA、BMad Loop、Game Dev Studio
- 通过 _bmad/custom/ 实现跨更新的项目级自定义

## 适用场景

- 在支持 skills 的 AI 编码工具中按敏捷流程交付软件
- 为现有代码库引入规格与架构规划流程
- 团队在会话间共享产品决策与工单上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: - **One front door, unlimited power** — The **BMad Agent (`bmad`)** is your Chief of Staff: ask it anything, let it
> L34: You need an AI coding tool that supports skills (such as Claude Code, Codex, or Cursor), uv for BMad setup and Pyth
> L45: `npx bmad-method` wraps the Skills CLI (`install`, `update`, `status`), lets you pick modules and coding tools once

## 星数曲线

```mermaid
xychart-beta
    title "bmad-code-org/BMAD-METHOD 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 54363 --> 56028
    line [54684, 54744, 54782, 54817, 54858, 54501, 55126, 55225, 55269, 55305, 55346, 55367, 55398, 55432, 55480, 55519, 55550, 55578, 55601, 55627, 55670, 55744, 55794, 55842, 55859, 55890, 55890]
```

2026-10-29 54,684 → 2026-12-01 55,890（+1,206）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ac8a7564eab5` · [字段定义](../../DATASET.md)*
