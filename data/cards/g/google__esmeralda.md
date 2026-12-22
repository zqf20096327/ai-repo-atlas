# google/esmeralda

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/google/esmeralda) · [官网](https://google.github.io/esmeralda/) · 组织维护

**企业团队在 Google Cloud 部署治理型多智能体平台的参考架构**

面向在 Google Cloud 上将多智能体系统推进到生产环境的企业团队，提供一套 Terraform/Terragrunt 基础设施蓝图与 esmeralda CLI。架构分为 L0–L5 六层，通过私有 DNS、Agent Registry、env.yaml 与 agent.yaml 四个契约让七个工程团队并行交付；内置 SPIFFE 代理身份、中央 Agent Gateway 出站管控、Apigee 令牌配额、BigQuery 按团队计费视图。CLI 不发布在 PyPI，需从仓库检出后以 uv run 运行，依赖 uv/gcloud/terraform/terragrunt 等工具链。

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

- L0–L5 六层解耦架构，七个团队按稳定契约并行交付
- SPIFFE 代理身份 + 中央 Agent Gateway 默认拒绝出站管控
- Apigee 令牌配额与 BigQuery 按团队/按代理计费视图
- esmeralda CLI 提供 plan/apply 守卫、目录解析与只读 MCP server

## 适用场景

- 把部门的 ADK/A2A 智能体接入带出站治理的企业平台
- 为多团队搭建智能体私有 MCP 工具服务与内网路由
- 建立按团队计量的 LLM 用量与 FinOps 审计体系

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source blueprint for a governed multi-agent platform on Google Cloud: ADK and A2A agents on Agent Runtime, 
> L75: |**Unified Developer CLI**|**`esmeralda` CLI, Central Provider Pins & MCP Server**|First-class CLI (`uv run esmeral

## 星数曲线

```mermaid
xychart-beta
    title "google/esmeralda 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 29 --> 46
    line [30, 34, 35, 36, 37, 38, 39, 40, 42, 44, 45, 45]
```

2026-11-23 30 → 2026-12-22 45（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `97298868ba7f` · [字段定义](../../DATASET.md)*
