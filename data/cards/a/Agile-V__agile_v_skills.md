# Agile-V/agile_v_skills

⭐ 60 · Python · CC-BY-SA-4.0 · 推送 2026-12-20 · [GitHub](https://github.com/Agile-V/agile_v_skills) · [官网](https://agile-v.org/) · 组织维护

**给 AI 辅助工程加审批与留痕的 agent 技能库（49 技能）**

以 Agent Skills 形式交付的工程治理层：49 个技能为 AI 编码代理定义角色分工与流程约束，要求需求先经人工批准冻结为基线、测试设计独立于实现、由独立 verifier 挑战实现、发布前经 Human Gates 人工决策，并用 JSON Schema 证据与类型化追溯链接记录全过程。覆盖 Python、JS/TS、NestJS、Dart/Flutter、嵌入式 C/C++ 五个领域，支持 Claude Code、Cursor、VS Code、GitHub Copilot 等平台的项目级或用户级安装，并带契约测试套件与基准用例。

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

- 49 个技能与 48 个证据 schema，机器可读目录 catalog/skills.json
- 独立验证角色与人工审批门（Human Gates），实现不自我评分
- 风险分级 L0-L4 与六种安装档案（core-minimal 到 regulated）
- 支持 Claude Code/Cursor/VS Code/GitHub Copilot 的项目级或用户级安装

## 适用场景

- 给 AI 辅助的代码变更建立可审查的需求与验收标准
- 在监管或安全敏感项目中留存可审计的工程证据
- 多个 agent 会话间保持稳定基线与可复现交接
- 要求人工批准需求、豁免与发布决定

## 场景标签

 · 领域:开发工具/工程流程治理

## 证据(README 行号)

> L18: Agile V is a tool-agnostic, human-governed assurance layer for AI-assisted engineering. It gives agents explicit ro
> L76: |**49 skills**|Machine-readable `catalog/skills.json` and the Skill Routing Guide|
> L149: |Claude Code|`.claude/skills/`|Repository guide · Official docs|

## 星数曲线

```mermaid
xychart-beta
    title "Agile-V/agile_v_skills 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-21", "2026-12-24"]
    y-axis "stars" 55 --> 61
    line [56, 57, 58, 59, 60, 60]
```

2026-11-25 56 → 2026-12-24 60（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `dfb5255cebf0` · [字段定义](../../DATASET.md)*
