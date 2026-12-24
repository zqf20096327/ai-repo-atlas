# NVIDIA/SkillEvaluator

⭐ 5,139 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/NVIDIA/SkillEvaluator) · [官网](https://docs.nvidia.com/skills/skillevaluator/) · 组织维护

**评估 AI agent 技能与插件质量、安全与实际效果的三层框架**

SkillEvaluator 是面向 AI agent 技能（Agent Skills 规范定义的指令文件夹）与插件的评估框架，分三层运行：Tier 1 静态验证（质量评分、schema、PII、许可、安全扫描与 harness 兼容检查，500+ 规则，无需 LLM key）；Tier 2 语义重叠去重（基于嵌入与对话）；Tier 3 真实 agent 评测，比较带/不带技能的任务结果以度量技能增益。提供 CLI、可复用 GitHub/GitLab CI 模板，属 NVIDIA Verified Skills 流水线的一部分；Tier 3 默认依赖 Docker 沙箱。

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

- 三层评估管线：静态验证、语义去重、live agent 评测（度量 skill lift）
- 500+ 静态规则与检测模式，Tier 1 无需 API key、GPU 或 Docker
- 可复用 GitHub/GitLab CI 模板，合并前自动执行质量与安全检查
- harness-check 检测 Claude Code、Codex 等运行时能否加载技能

## 适用场景

- 发布 agent 技能前检查质量、安全与运行时兼容性
- 在 CI 中自动验证仓库中每次技能变更
- 评估一个技能是否真正提升 agent 的任务表现
- 检测多个技能之间的指令重叠与冗余

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L17: SkillEvaluator checks AI agent skills and plugins, and measures a skill's effect
> L65: After all-tier setup with NVIDIA Build,
> L214: |Tier 3: Live Agent Evaluation|Does the skill help the agent?|`skillevaluator tier3 ./my-skill`|Provider access, a

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/SkillEvaluator 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4389 --> 5178
    line [4454, 4551, 4581, 4614, 4636, 4686, 4716, 4760, 4792, 4807, 4826, 4845, 4868, 4916, 4932, 4944, 4954, 4965, 4998, 5012, 5036, 5042, 5055, 5066, 5086, 5101, 5113]
```

2026-11-25 4,454 → 2026-12-24 5,113（+659）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ba0787789e7e` · [字段定义](../../DATASET.md)*
