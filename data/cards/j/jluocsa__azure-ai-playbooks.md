# jluocsa/azure-ai-playbooks

⭐ 15 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/jluocsa/azure-ai-playbooks) · [官网](https://jluocsa.github.io/azure-ai-playbooks/) · 个人维护

**面向企业的 Azure OpenAI 架构手册集：缓存迁移、PTU 测算与发布门禁**

一组面向 Azure OpenAI / Microsoft Foundry 的企业架构手册仓库，内容包括 GPT-5.6/6/6.1 prompt caching 迁移指南（15 章）、浏览器端 PTU 与缓存分片测算器、APIM 429 溢出到 PAYG 的 SKU 感知路由方案、受监管行业的 ethical-wall 配置、零依赖 Python AST 检查器 pcr_lint.py 与 KQL 发布门禁、ADR 模板和 C1–C15 发布清单。面向在企业环境落地 Azure OpenAI 的架构师与工程团队。仓库自述处于实验/pilot 状态，内容可能快速演进。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Playbook 01：prompt caching 迁移指南含 Pos 1–6 前缀排序与 >15 RPM 键分片
- pcr_lint.py 零依赖 AST 检查器识别 PCR001–PCR006 反模式，附 GitHub Action
- 浏览器端双区间 PTU/分片测算器与 30 分钟客户 intake 评分卡
- KQL 发布门禁监测 DeployPeakNormTPM、HitRatePct 等指标

## 适用场景

- 从 GPT-4o 迁移到 GPT-5.6/6 时核算 PTU 容量与缓存命中率
- 在 CI 中拦截破坏 prompt 缓存的代码反模式
- 为申报/审计类季节性流量设计 APIM 429 溢出与成本优化
- 受监管行业建立客户数据隔离的 ethical-wall 部署姿态

## 场景标签

`教程课程` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: **Production-proven architecture playbooks, interactive PTU & FinOps sizing calculators, regulated ethical-wall prof
> L59: > **Positioning:** Microsoft Learn is the authoritative single-service specification and Azure Architecture Center 
> L73: Every automation kit is **MIT-licensed**, **zero-dependency**, and ready to drop straight into GitHub Actions, Azur

## 星数曲线

```mermaid
xychart-beta
    title "jluocsa/azure-ai-playbooks 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-17", "2026-12-21", "2027-01-02"]
    y-axis "stars" 4 --> 16
    line [5, 8, 15, 15]
```

2026-12-07 5 → 2027-01-02 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `fb60ebee2e70` · [字段定义](../../DATASET.md)*
