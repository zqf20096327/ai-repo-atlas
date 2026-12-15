# NVIDIA/SkillEvaluator

⭐ 4,965 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/NVIDIA/SkillEvaluator) · [官网](https://docs.nvidia.com/skills/skillevaluator/) · 组织维护

**评测 AI agent 技能与插件质量的 CLI 与 CI 框架**

面向编写 Agent Skills 规范技能与插件的开发者的评测框架：三层流水线覆盖静态校验（500+ 规则：质量、schema、PII、许可、脚本 lint、SkillSpector/Gitleaks/Bandit 等安全扫描、harness 兼容检查）、基于嵌入的语义重复检测，以及接入真实 agent 的沙箱对照评估以量化技能对任务结果的影响。提供 CLI（pip/uv 安装）、GitHub/GitLab 可复用 CI 模板与一键 setup PR。Tier 1 无需 API key；全 tier 需配置模型 provider、扫描器与 Docker 沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层独立流水线：静态验证、去重、live agent 评估
- 500+ 静态规则与检测模式，Tier 1 无需 API key
- harness-check 预判 Claude Code/Codex 等能否加载技能
- 可复用 GitHub/GitLab CI 模板，合并前自动检查

## 适用场景

- 发布 agent 技能前批量执行质量与安全检查
- 在 CI 中自动校验每次技能变更
- 用带/不带技能的对照运行量化技能收益
- 检测多个技能间的语义重复与冲突

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: SkillEvaluator checks AI agent skills and plugins, and measures a skill's effect
> L24: Agent Skills specification. SkillEvaluator is part of
> L214: |Tier 2: Deduplication|Does guidance repeat or overlap?|`skillevaluator tier2 ./my-skill`|Embeddings and chat; add
> L215: |Tier 3: Live Agent Evaluation|Does the skill help the agent?|`skillevaluator tier3 ./my-skill`|Provider access, a

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/SkillEvaluator 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 2432 --> 5195
    line [2662, 3323, 3679, 4110, 4260, 4324, 4385, 4454, 4551, 4581, 4614, 4636, 4686, 4716, 4760, 4792, 4807, 4826, 4845, 4868, 4916, 4932, 4944, 4954, 4965]
```

2026-11-16 2,662 → 2026-12-15 4,965（+2,303）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a4910b9d9cf6` · [字段定义](../../DATASET.md)*
