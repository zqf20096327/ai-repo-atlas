# google/esmeralda

⭐ 46 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/google/esmeralda) · [官网](https://google.github.io/esmeralda/) · 组织维护

**面向企业的 Google Cloud 多 Agent 平台治理化部署蓝图**

在 Google Cloud 上部署受治理多 Agent 平台的 Terraform/Terragrunt 蓝图：ADK 与 A2A Agent 运行于 Agent Runtime，通过 Central Agent Gateway 执行出站调用治理、Agent Registry 白名单与 SPIFFE 身份校验，支持私有 MCP 工具服务器、Apigee LLM 令牌配额、Model Armor 检查（可选）与按团队 BigQuery 计费视图。附带 esmeralda CLI 用于守护式 plan/apply、目录解析与在线验证。面向需要将 Agent 从原型推进到生产的多团队企业组织。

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

- 六层解耦架构（L0 CI/CD 至 L5 Workloads），七个团队可并行交付
- Central Agent Gateway 按 Agent Registry 白名单与 SPIFFE 身份治理 Agent 出站调用
- Apigee LLM 令牌配额、按团队计费 BigQuery 视图（FinOps）
- esmeralda CLI：守护式 Terraform plan/apply、目录解析、只读 MCP server

## 适用场景

- 企业将多团队 AI Agent 从笔记本原型推进到受治理的生产环境
- 为 Agent 出站调用建立默认拒绝的零信任治理与身份体系
- 按部门统计 Agent 令牌成本与延迟并做计费分摊

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source blueprint for a governed multi-agent platform on Google Cloud: ADK and A2A agents on Agent Runtime, 
> L23: **Esmeralda** solves this with a **Decoupled Layered Architecture that enables Multi-Track Parallelism**. By separa
> L75: |**Unified Developer CLI**|**`esmeralda` CLI, Central Provider Pins & MCP Server**|First-class CLI (`uv run esmeral

## 星数曲线

```mermaid
xychart-beta
    title "google/esmeralda 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-28", "2027-01-02"]
    y-axis "stars" 36 --> 47
    line [37, 38, 39, 40, 42, 44, 45, 46, 46]
```

2026-12-03 37 → 2027-01-02 46（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `c6203f0346ad` · [字段定义](../../DATASET.md)*
