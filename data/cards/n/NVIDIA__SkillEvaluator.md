# NVIDIA/SkillEvaluator

⭐ 4,868 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/NVIDIA/SkillEvaluator) · [官网](https://docs.nvidia.com/skills/skillevaluator/) · 组织维护

**面向开发者的 AI agent 技能与插件质量评估 CLI**

SkillEvaluator 是一个三阶段评估框架，用于检查 AI agent 技能与插件：Tier 1 提供基于 500+ 静态规则的质量、schema、PII、许可与 Harness 兼容性检查及安全扫描；Tier 2 用嵌入模型做语义重叠去重；Tier 3 通过沙箱运行 agent，对比有无技能的任务结果来度量技能的实际影响。Tier 1 无需 API key 即可运行；完整流程需 NVIDIA Build 等模型提供商、扫描器与 Docker。提供 PyPI 安装的 CLI 与 GitHub/GitLab 可复用 CI 模板。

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

- 三阶段流水线：静态校验、语义去重、live agent 评估度量 skill lift
- Tier 1 基于 500+ 静态规则，无需 LLM key、GPU 或 Docker
- 安全扫描集成 SkillSpector、Gitleaks、Bandit 与可选 Semgrep
- 提供 GitHub/GitLab 可复用 CI 模板与 skillevaluator ci init 一键接入

## 适用场景

- 技能合并前在 CI 中做质量与安全门禁
- 检查技能能否被 Claude Code、Codex 等 agent 正确加载
- 检测多个技能间的语义重叠与重复指导
- 用带/不带技能的对比运行评估技能对任务结果的影响

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: SkillEvaluator checks AI agent skills and plugins, and measures a skill's effect
> L61: After all-tier setup with NVIDIA Build,
> L211: |Tier 3: Live Agent Evaluation|Does the skill help the agent?|`skillevaluator tier3 ./my-skill`|Provider access, a

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/SkillEvaluator 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 170 --> 5270
    line [595, 657, 683, 830, 1110, 1222, 1549, 2662, 3323, 3679, 4110, 4260, 4324, 4385, 4454, 4551, 4581, 4614, 4636, 4686, 4716, 4760, 4792, 4807, 4826, 4845, 4845]
```

2026-11-07 595 → 2026-12-08 4,845（+4,250）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `eeddeaf8ca7d` · [字段定义](../../DATASET.md)*
