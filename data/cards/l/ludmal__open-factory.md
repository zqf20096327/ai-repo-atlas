# ludmal/open-factory

⭐ 3 · MIT · 推送 2026-11-16 · [GitHub](https://github.com/ludmal/open-factory) · 个人维护

**为 AI 编码工具提供的工单到合并的自动化流水线技能**

以 Agent Skills 形式交付的编排框架：把工单、epic 或一句话指令转成 GitHub issue，依次经分析、生成 OpenSpec 规格、并行开发（每工作包独立 git worktree）、隐藏场景验证、独立评审，最终 squash 合并到目标分支；状态全部存于 GitHub 标签与评论，支持中断续跑。默认 dark factory 模式，合并前无人审阅；从不部署到生产。基于 Claude Code 构建，其他工具经 Agent Skills/OpenSpec 标准支持但声明未经测试。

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

- 六阶段流水线：Intake→Analyse→Spec→Build×N→Verify→Review→Release
- 隐藏 holdout 场景与独立评审上下文，检查规格覆盖与门禁篡改
- 状态存于 GitHub 标签/评论，崩溃后可从断点续跑
- policy 配置：人工审批点、修复轮数上限、7 天回滚熔断

## 适用场景

- 把 backlog 里的工单批量交给 agent 流水线开发并合并
- 对 auth/支付/迁移类变更设置人工卡点后再放行
- 在非生产目标分支上以 dark factory 模式自动消化 issue 队列

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A software factory for AI coding agents:** Claude Code, Codex, Gemini CLI, GitHub Copilot, Cursor, or any tool
> L48: |2|**Spec**|spec-writer (Opus)|Writes an OpenSpec change on `factory/<id>`: proposal, delta specs (requirements, ea
> L80: > Built on Claude Code. The other tools are supported through the open Agent Skills and OpenSpec standards

## 星数曲线

```mermaid
xychart-beta
    title "ludmal/open-factory 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-28 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `f9470479ca1a` · [字段定义](../../DATASET.md)*
