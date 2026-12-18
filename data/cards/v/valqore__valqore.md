# valqore/valqore

⭐ 1,554 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/valqore/valqore) · [官网](https://www.valqore.io) · 组织维护

**扫描 K8s/Terraform/云资源的治理引擎，输出评分与放行/拦截判定**

基础设施治理引擎：读取 Kubernetes 清单、Terraform 配置与云资源，按 1,432 条内置规则（分属 19 个合规包）返回 0-100 评分与 PASS/PASS_WITH_MONITORING/BLOCK 判定，覆盖安全、成本、碳排放、合规与 AI 治理。核心引擎免密钥运行，通过 Docker 镜像分发；提供 CLI、K8s 准入控制（Helm chart）、VS Code/Freelens 扩展与 MCP 接口五种使用方式。AI 功能（离线模型驱动的解释与对话）需单独许可的镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,432 条内置规则与 19 个合规包（含 EU AI Act、OWASP Agentic、HIPAA 等）
- 五种运行面：CLI/Docker、K8s 准入控制、VS Code、Freelens、MCP
- AI agent 治理：agent-audit 对 agent 舰队评分，agent-gate 拦截变更
- GreenOps 内置：77 个云区域的电网碳强度数据与碳预算

## 适用场景

- 在 CI/PR 中对清单和 Terraform 变更做安全与成本门禁
- 集群侧通过准入策略强制合规，拦截不合规的 agent 工作负载
- 盘点集群中已运行的 AI agent 并出具治理审计证据（OSCAL）
- 按区域碳强度优化工作负载部署并追踪 CO2e 排放

## 场景标签

 · 领域:DevOps/云基础设施治理

## 证据(README 行号)

> L11: Valqore is an infrastructure governance engine that scans Kubernetes manifests, Terraform configurations, and cloud
> L86: - **AI Scan** — one command runs evaluate + drift detection + AI-powered explanation. The AI image includes a fine-
> L100: |`ghcr.io/valqore/engine:latest`|**Free, public, tokenless**|All 1,432 rules, scoring, drift, billing, compliance,

## 星数曲线

```mermaid
xychart-beta
    title "valqore/valqore 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1528 --> 1848
    line [1822, 1602, 1569, 1568, 1567, 1566, 1562, 1560, 1558, 1556, 1554, 1556, 1555, 1554, 1554]
```

2026-11-19 1,822 → 2026-12-18 1,554（-268）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7b188a134104` · [字段定义](../../DATASET.md)*
