# Agile-V/agile_v_skills

⭐ 59 · Python · CC-BY-SA-4.0 · 推送 2026-12-02 · [GitHub](https://github.com/Agile-V/agile_v_skills) · [官网](https://agile-v.org/) · 组织维护

**为 AI 辅助工程提供可审计需求、独立验证与人工审批门的技能库**

Agile V 是一套面向 AI 辅助工程的治理/保障技能集合：49 个 Agent Skills 与 47 个证据 schema，将需求冻结为基线、由独立角色设计测试与验证、在关键节点设 Human Gates 由人工批准，并用类型化追溯链接需求、工件、测试与证据。支持按风险分级选择 core-minimal 至 regulated 六种安装画像，覆盖 Python、JS/TS、NestJS、Dart/Flutter、嵌入式 C/C++ 五个构建域。声明与 ISO 9001/27001 对齐（设计阶段）、GxP 感知，但明确不构成认证或合规批准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | CC-BY-SA-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 49 个技能与 47 个 JSON Schema 证据结构，含 AI 溯源记录
- 独立验证角色（red-team-verifier）避免构建者自评
- Human Gates 记录审批权限、证据与残余风险
- 支持 Claude Code、Cursor、VS Code、GitHub Copilot 平台目录

## 适用场景

- AI 辅助变更需要可评审的需求与验收标准
- 受监管或安全相关项目需要持久化证据链
- 多个 agent 会话之间需要稳定基线与可复现交接
- 团队要求人工批准需求、豁免与发布决策

## 场景标签

`代码审查` `Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L18: Agile V is a tool-agnostic, human-governed assurance layer for AI-assisted engineering. It gives agents explicit ro
> L76: |**49 skills**|Machine-readable `catalog/skills.json` and the Skill Routing Guide|
> L147: |Claude Code|`.claude/skills/`|Repository guide · Official docs|

## 星数曲线

```mermaid
xychart-beta
    title "Agile-V/agile_v_skills 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-19", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 53 --> 60
    line [54, 55, 56, 57, 58, 59, 59]
```

2026-11-06 54 → 2026-12-06 59（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d52ab795f810` · [字段定义](../../DATASET.md)*
