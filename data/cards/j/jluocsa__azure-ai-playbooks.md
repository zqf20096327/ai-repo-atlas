# jluocsa/azure-ai-playbooks

⭐ 15 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jluocsa/azure-ai-playbooks) · [官网](https://jluocsa.github.io/azure-ai-playbooks/) · 个人维护

**面向企业的 Azure OpenAI 架构手册与 PTU/缓存调优工具集**

针对 Azure OpenAI / Microsoft Foundry 的企业架构手册仓库：提供 GPT-5.6/6/6.1 prompt caching 迁移指南（15 章 Playbook 01）、浏览器端 PTU 与 FinOps 计算器、受监管行业伦理墙配置、零依赖 Python AST linter（pcr_lint.py）、KQL 发布门禁、GitHub Action、ADR 模板与 C1–C15 迁移清单。定位为 Microsoft Learn 与 Azure Architecture Center 之外的企业落地执行层，全部工具以 MIT 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pcr_lint.py 零依赖 AST linter，检出 PCR001–PCR006 缓存反模式
- 浏览器端双态 PTU/缓存分片计算器（无需遥测数据）
- App Insights KQL 发布门禁与可复用 GitHub Action
- 受监管行业伦理墙 Profile 与 FinOps 计费 KQL

## 适用场景

- 从 GPT-4o 迁移到 GPT-5.6/6 前评估 PTU 容量与缓存命中率
- 为 PR/CI 流程建立提示缓存就绪检查与发布门禁
- 合规行业（法务/税务/金融）设计客户数据隔离与成本分摊
- 30 分钟接入评估并生成 3 周交付范围

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: **Production-proven architecture playbooks, interactive PTU & FinOps sizing calculators, regulated ethical-wall prof
> L69: Every automation kit is **MIT-licensed**, **zero-dependency**, and ready to drop straight into GitHub Actions, Azur
> L117: |**Playbook 01 · Prompt Caching &amp; PTU Readiness (GPT-5.6+)**|**Live `v1.0`**|15 chapters covering Model 2 stat

## 星数曲线

```mermaid
xychart-beta
    title "jluocsa/azure-ai-playbooks 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-17", "2026-12-21", "2026-12-24"]
    y-axis "stars" 4 --> 16
    line [5, 8, 15, 15]
```

2026-12-07 5 → 2026-12-24 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `d7e6132a94ff` · [字段定义](../../DATASET.md)*
