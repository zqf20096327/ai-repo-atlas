# joel-n6/NW-Agentic-Software-Factory

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/joel-n6/NW-Agentic-Software-Factory) · 个人维护

**面向研发流程的可验证 AI 软件工厂，多 agent 承接任务并交付审计证据**

开源研究项目：AI 软件工厂承接任务、构建代码变更，并输出供审查/发布所需的证据（审查报告、已验证 Git diff、Git bundle）。采用 DORA 推荐的小批量、频繁集成到受保护 main、自动化测试等实践；用 Temporal 记录运行历史、Lima 隔离 worker、经审查的 Git 来源提供角色/技能/上下文；任务所有权、权限与发布由独立控制面管理。当前为独立 alpha，提供签名的 macOS arm64 候选版本，也可从源码重建；Apache-2.0 许可，Go 实现（提供 make check-go）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任务承接→构建变更→审查证据交付的流水线（审查报告+已验证 Git diff）
- Temporal 运行历史 + Lima 隔离 worker + 多仓库 worktree 隔离
- 支持多模型 provider，任务所有权/权限/发布分离控制
- 遵循 DORA 小批量、trunk-based、自动化测试实践

## 适用场景

- 让 AI agent 承接开发任务并产出可审查的变更与证据
- 需要任务所有权、权限与发布管控分离的多仓库开发
- 按 DORA 实践组织 AI 参与的软件交付流程

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L15: The factory uses Temporal for run history, Lima for isolated workers, and reviewed Git sources for roles, skills, a
> L35: - Gateway evaluation prioritizes portable model/tool access, skills, and managed harness settings.

## 星数曲线

```mermaid
xychart-beta
    title "joel-n6/NW-Agentic-Software-Factory 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `6287cc21b218` · [字段定义](../../DATASET.md)*
