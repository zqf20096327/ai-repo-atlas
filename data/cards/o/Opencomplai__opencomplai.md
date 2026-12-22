# Opencomplai/opencomplai

⭐ 20 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Opencomplai/opencomplai) · [官网](https://opencomplai.com/) · 个人维护

**给 AI 团队的 EU AI Act 合规 CI 检查工具**

以 Compliance-as-Code 形式将 EU AI Act 义务检查嵌入 CI/CD 流水线：pip 安装的 CLI 与规则引擎扫描仓库，逐条记录义务为 Met/Partial/Missing/Unverified，生成带证据哈希的 compliance-artifact.json，可阻断违规构建。支持多框架目标（NIST AI RMF、ISO/IEC 42001 等 24 个 pack，映射均待外部评审），提供 GitHub Actions/GitLab CI 集成、Annex IV 文档生成、持久控制登记册，默认离线运行。面向构建、微调或大幅修改 AI 系统的团队；定位明确非 GRC 平台或 eval 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CI/CD 中按发布运行 EU AI Act 义务检查并以退出码阻断违规构建
- 单次评估可同时对照 EU AI Act 与 NIST AI RMF 等 24 个框架 pack
- 生成带证据哈希的 compliance-artifact.json 与 Annex IV 文档
- 提供托管版 EU AI Act Checker 与本地离线版本

## 适用场景

- AI 系统每次发布前在 CI 中自动执行 EU AI Act 检查
- 识别系统是否属高风险并整理义务差距清单
- 生成 Annex IV 风格文档作为发布门槛

## 场景标签

 · 领域:AI 治理/合规自动化

## 证据(README 行号)

> L1: # OpenComplAI: Compliance-as-Code for AI Pipelines
> L5: OpenComplAI brings AI compliance directly into your CI/CD pipeline, turning fragmented legal mandates into automated
> L64: Teams that build, fine-tune or substantially modify AI systems and need a per-release EU AI Act check in CI.

## 星数曲线

```mermaid
xychart-beta
    title "Opencomplai/opencomplai 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-22"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-23 19 → 2026-12-22 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `657cbc95badd` · [字段定义](../../DATASET.md)*
