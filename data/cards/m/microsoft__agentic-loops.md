# microsoft/agentic-loops

⭐ 12 · MIT · 推送 2026-12-24 · [GitHub](https://github.com/microsoft/agentic-loops) · 组织维护

**为任意仓库接入 GitHub Copilot 智能体循环的治理框架模板**

面向 GitHub Copilot 的项目无关智能体治理框架：安装时选择 pack（1/4/5 个角色智能体或单一通才）与工作流（worktree 或 feature 分支），生成护栏、技能文件、门禁配方与工作记录模板，使智能体在分工车道内循环完成设计、实现、验证、审查与 git 操作，并通过回顾循环从既往工作中更新自身规则。人类负责设计车道与护栏并做最终决策；安装为一次性操作，目标仓库拥有全部安装文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 pack：1-pack 通才、4-pack（assistant/architect/coder/verifier）、5-pack 增加追踪者
- 两种工作流：linked worktree + 日志，或 feature 分支 + 编号记录模板
- 回顾循环（≥5 个功能触发一次）实现自我学习与规则改进
- 一次性安装，技能装入 ~/.copilot/skills/ 且目标仓库拥有所有安装文件

## 适用场景

- 为已有仓库引入可审查的 Copilot 智能体协作流程
- 让多角色智能体按分工与门禁完成小步切片开发
- 通过回顾循环持续改进智能体的护栏与工作方法

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: A **project-agnostic agent-governance framework for GitHub Copilot**. Its guardrails and skills keep
> L13: ## Packs

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/agentic-loops 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-10 10 → 2026-12-25 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `60df78fcabe3` · [字段定义](../../DATASET.md)*
