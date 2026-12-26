# Opencomplai/opencomplai

⭐ 20 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Opencomplai/opencomplai) · [官网](https://opencomplai.com/) · 个人维护

**面向 AI 开发团队的 EU AI Act 合规自动化 CI 工具**

将合规检查嵌入 CI/CD 流水线的开源合规引擎：扫描代码库并按 EU AI Act 条款逐项记录义务，输出 Met/Partial/Missing/Unverified 状态与 compliance-artifact.json 证据工件，通过退出码阻断违规构建。支持 EU AI Act 原生评估与 NIST AI RMF 等框架从同一证据重投影，共 24 个框架包；维护持久控制寄存器与 Annex IV 文档生成，声明只汇编证据而不认证合规。以 CLI、规则引擎与 Python SDK 组成，AGPL-3.0 许可，另有商业版托管仪表盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 扫描代码库逐条记录 EU AI Act 义务，输出 Met/Partial/Missing/Unverified 判定
- CI 门禁：违规构建可通过退出码阻断（exit codes 0-4）
- 同一证据旁路评估 24 个框架包（NIST AI RMF、ISO 42001、DORA 等）
- Annex IV 文档生成对未提供的字段输出显式 attestation 占位符

## 适用场景

- 为 AI 系统的每次发布在 CI 中运行 EU AI Act 合规检查
- 生成带证据哈希的合规工件用于审计留档
- 用交互式检查器判断系统是否落入 EU AI Act 高风险分类

## 场景标签

 · 领域:AI 治理/合规自动化

## 证据(README 行号)

> L1: # OpenComplAI: Compliance-as-Code for AI Pipelines
> L43: - **Prevent Non-Compliance:** Gate releases by blocking builds that violate safety rules.
> L64: Teams that build, fine-tune or substantially modify AI systems and need a per-release EU AI Act check in CI.

## 星数曲线

```mermaid
xychart-beta
    title "Opencomplai/opencomplai 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ffbd06c7af62` · [字段定义](../../DATASET.md)*
