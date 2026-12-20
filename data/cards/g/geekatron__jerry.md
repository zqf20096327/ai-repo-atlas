# geekatron/jerry

⭐ 38 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/geekatron/jerry) · [官网](https://jerry.geekatron.org) · 个人维护

**给 Claude Code 会话加行为护栏与知识积累的插件**

以 Claude Code 插件形式发布，为会话提供结构化问题求解、任务跟踪与知识管理：通过 8 个专用 agent、6 个斜杠命令技能（问题分析、工作项管理、系统工程流程、多阶段编排、ADR、会议纪要解析）组织工作流，并将输出持久化到文件，以应对上下文膨胀导致的性能下降（Context Rot）。经本地 marketplace 安装，主要在 macOS 上开发测试，Windows 仍在移植中；使用本插件无需安装 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个专用 agent 与 6 个斜杠命令技能
- 输出持久化到 docs/ 文件，跨会话保留知识
- 本地 marketplace 安装，/plugin 命令更新
- CI 在 macOS、Ubuntu、Windows 上测试

## 适用场景

- 让 Claude Code 会话有任务跟踪与依赖管理
- 按 NPR 7123.1D 流程做需求定义与架构决策
- 多阶段工作流编排并保留检查点
- 解析会议纪要并沉淀为项目知识库

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: > A Claude Code plugin for behavior and workflow guardrails with knowledge accrual.
> L10: Jerry is a **Claude Code plugin** that adds structured problem-solving capabilities, work tracking, and knowledge m
> L21: - Claude Code installed and configured

## 星数曲线

```mermaid
xychart-beta
    title "geekatron/jerry 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-17", "2026-12-20"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-21 37 → 2026-12-20 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `aea93080e743` · [字段定义](../../DATASET.md)*
