# lufox-digital/agent-harness-skill

⭐ 10 · Shell · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/lufox-digital/agent-harness-skill) · [官网](https://github.com/lufox-digital/claude-code-marketplace) · 组织维护

**给仓库搭建并验证 agent 就绪基础设施的 Claude Code 技能**

以 Claude Code 技能形式分发，用于在仓库中初始化、校验并强制执行 agent-harness 基础设施：生成 AGENTS.md 索引、CI 工作流、git hooks 等三层强制机制（hard/automatic/soft），并按 Basic/Verified/Enforced 三级成熟度审计仓库的 agent 就绪程度。遵循 verify-first 原则，先检查一致性再补齐缺失产物。校验脚本可脱离技能独立以 bash 运行。提供 Claude Code Marketplace、skills 目录 git clone、Composer、npm、npx 等多种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层强制机制：CI/分支保护（hard）、.envrc 与 git hooks（automatic）、约定（soft）
- 三级成熟度模型（Basic/Verified/Enforced）与一致性校验
- verify-harness.sh 校验脚本可独立于技能以 bash 运行
- 支持 Marketplace、skills 目录、Composer、npm、npx、git clone 多种安装方式

## 适用场景

- 让仓库对 AI 编码代理就绪并防止约定漂移
- 在 CI 中强制校验 AGENTS.md 与文档命令的一致性
- 审计仓库的 agent-harness 成熟度等级

## 场景标签

 · 领域:开发工具/AI 编码代理基础设施

## 证据(README 行号)

> L7: Agent Skill for bootstrapping, verifying, and enforcing agent-harness infrastructure in repositories. Makes repos ag
> L11: Agent harness is repo-level infrastructure that makes AI coding agents reliable. Instead of relying on individual s
> L13: The skill follows the "verify-first" principle: it primarily checks consistency, secondarily creates missing artefa

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/agent-harness-skill 星数(近 2 点)"
    x-axis ["2026-12-14", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `75b34a5a5d76` · [字段定义](../../DATASET.md)*
