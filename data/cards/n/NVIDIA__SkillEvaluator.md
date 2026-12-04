# NVIDIA/SkillEvaluator

⭐ 4,792 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/NVIDIA/SkillEvaluator) · [官网](https://docs.nvidia.com/skills/skillevaluator/) · 组织维护

**为开发者评测 AI agent 技能质量与安全的三层框架**

NVIDIA 出品的 CLI/CI 框架，用于检查 AI agent 技能与插件：Tier 1 提供 500+ 静态规则的质量、schema、PII、许可证、Unicode 与脚本检查及 harness 兼容性检测，安全扫描依托 SkillSpector、Gitleaks、Bandit 与可选 Semgrep；Tier 2 做嵌入语义去重；Tier 3 通过 Docker 沙箱中的 agent 实测技能对任务结果的影响。无 key 即可跑静态质量检查；全层需 NVIDIA Build 等 provider 密钥。提供 GitHub/GitLab CI 模板与 `skillevaluator ci init` 一键接入。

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

- 三层流水线：静态校验、语义去重、live agent 评测技能增益
- 500+ 静态规则与检测模式，无 LLM key 即可运行 Tier 1
- harness-check 检测 Claude Code/Codex 等能否加载技能
- 可复用 GitHub/GitLab CI 模板，`ci init` 生成 setup PR

## 适用场景

- 技能合并前在 CI 里做质量与安全门禁
- 检测技能文件能否被目标 agent harness 正确加载
- 用嵌入与目录对比发现技能间重复指导
- 生成合成评测数据集并实测技能对 agent 表现的增益

## 场景标签

`模型评测` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: SkillEvaluator checks AI agent skills and plugins, and measures a skill's effect
> L26: Agent Skills specification. SkillEvaluator is part of
> L211: |Tier 3: Live Agent Evaluation|Does the skill help the agent?|`skillevaluator tier3 ./my-skill`|Provider access, a

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/SkillEvaluator 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 176 --> 5211
    line [616, 617, 618, 595, 657, 683, 830, 1110, 1222, 1549, 2662, 3323, 3679, 4110, 4260, 4324, 4385, 4454, 4551, 4581, 4614, 4636, 4686, 4716, 4760, 4792]
```

2026-10-31 616 → 2026-12-04 4,792（+4,176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `8be897b8778b` · [字段定义](../../DATASET.md)*
