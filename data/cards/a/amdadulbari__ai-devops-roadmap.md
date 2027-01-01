# amdadulbari/ai-devops-roadmap

⭐ 16 · NOASSERTION · 推送 2026-11-16 · [GitHub](https://github.com/amdadulbari/ai-devops-roadmap) · 个人维护

**DevOps/SRE 工程师在运维工作中安全使用 AI 的路线图**

一份面向 DevOps、平台工程与 SRE 工作的实践路线图，按七个主题组织（AI 基础、日常运维、监控、告警事件、CI/CD 与 GitOps、自建助手、生产安全），配套提示词库、可运行示例、工具目录与术语表。核心机制是 Assist/Gate/Auto 三级信任模型，要求人审与策略检查介入生产变更；以文档、提示词和示例形式提供，无可执行安装物。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Assist/Gate/Auto 三级信任分级控制 AI 在生产中的权限
- 按主题组织的提示词库与可运行示例（监控、告警、PR 审查等）
- 涵盖 metrics/logs/traces 的 AI 辅助可观测性实践
- k8sgpt、kubectl-ai、HolmesGPT 等工具目录并标注信任级别

## 适用场景

- 作为平台/SRE 工程师查找 AI 辅助监控与排障的实践方法
- 制定团队在生产环境中引入 AI 的安全边界与审批流程
- 为告警分诊、事后复盘（postmortem）找现成的提示词模板

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # AI for DevOps: A Practical Roadmap
> L29: |7. Production safety|Least privilege, policy gating, audit, and cost|Secure|
> L56: - tools: a curated catalog of AI-for-DevOps tools, each with a trust level.

## 星数曲线

```mermaid
xychart-beta
    title "amdadulbari/ai-devops-roadmap 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d5113151d608` · [字段定义](../../DATASET.md)*
