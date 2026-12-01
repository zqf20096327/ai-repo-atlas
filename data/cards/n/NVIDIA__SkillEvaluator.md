# NVIDIA/SkillEvaluator

⭐ 4,686 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/NVIDIA/SkillEvaluator) · [官网](https://docs.nvidia.com/skills/skillevaluator/) · 组织维护

**评估 AI agent 技能质量、安全与实际效果的 CLI 与 CI 框架**

SkillEvaluator 是一个面向 AI agent 技能（skill）与插件的三层评估框架：Tier 1 做静态校验（质量、schema、版本、PII、许可证、Unicode、脚本 lint、Harness 兼容性检查），安全扫描使用 SkillSpector、Gitleaks、Bandit 及可选 Semgrep；Tier 2 用嵌入做语义去重与重叠检测；Tier 3 在 Docker 沙箱中做带/不带技能的对照运行以度量技能提升。Tier 1 无需 API key 即可运行；完整三层需配置 provider、扫描器与沙箱。提供 pip 安装的 CLI、可复用的 GitHub/GitLab CI 模板，属 NVIDIA Verified Skills 流水线的一部分。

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

- 500+ 静态规则与检测模式，Tier 1 质量检查无需 LLM key、GPU 或 Docker
- Harness Check 检测技能能否被 codex、claude-code 等 agent 运行时加载
- Tier 3 对照运行度量技能对 agent 任务结果的实际提升，沙箱默认 Docker
- skillevaluator ci init 生成 GitHub/GitLab CI 质量门禁配置

## 适用场景

- 合并前对 agent 技能做质量与安全门禁检查
- 检测技能在 claude-code/codex 等运行时中的加载兼容性
- 评估某个技能对 agent 任务完成率的实际影响
- 为技能仓库接入自动化评估 CI 流水线

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: SkillEvaluator checks AI agent skills and plugins, and measures a skill's effect
> L26: Agent Skills specification. SkillEvaluator is part of
> L208: |Tier 1: Validation|Is the skill safe, well-formed and harness-compatible?|`skillevaluator tier1 ./my-skill --no-l

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/SkillEvaluator 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 186 --> 5095
    line [606, 609, 612, 616, 617, 618, 595, 657, 683, 830, 1110, 1222, 1549, 2662, 3323, 3679, 4110, 4260, 4324, 4385, 4454, 4551, 4581, 4614, 4636, 4686, 4686]
```

2026-10-28 606 → 2026-12-01 4,686（+4,080）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `bbb695b802d9` · [字段定义](../../DATASET.md)*
