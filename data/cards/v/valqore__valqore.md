# valqore/valqore

⭐ 1,554 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/valqore/valqore) · [官网](https://www.valqore.io) · 组织维护

**扫描 K8s/Terraform/云资源的治理引擎，输出评分与裁决**

基础设施治理引擎：扫描 Kubernetes manifest、Terraform 配置和云资源，输出 0-100 评分与 PASS/BLOCK 裁决。内置 1,432 条规则、19 个合规包（含 EU AI Act、HIPAA、SOC2 等），覆盖安全、成本、碳排（GreenOps）与 AI 治理。支持五种运行形态：CLI/Docker、K8s admission control（helm 安装原生 ValidatingAdmissionPolicy）、VS Code/Freelens 扩展、面向 Claude/Cursor 的 MCP（143 个工具）。确定性核心免 key 免注册；AI 功能（离线模型、自然语言对话）需单独许可镜像。镜像为编译发布、双架构、cosign 签名并带 SBOM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,432 条内置规则与 19 个合规包，扫描输出评分与 PASS/BLOCK 裁决
- K8s 集群通过 8 个原生 ValidatingAdmissionPolicy 执行策略，引擎不在数据路径中
- agent-audit/agent-gate 对 AI agent 治理姿态打分并拦截超风险变更，可导出 OSCAL
- GreenOps：77 个云区域碳强度数据、CO2e 估算、碳预算与 GPU 排放跟踪

## 适用场景

- 在 CI/PR 阶段对部署变更做成本与安全门禁
- 审计集群中已运行的 AI agent 的治理状态
- 对 AI/ML 工作负载上生产做 EU AI Act 合规拦截
- 估算与管控云资源碳排与月度成本

## 场景标签

 · 领域:云基础设施治理/DevOps

## 证据(README 行号)

> L11: Valqore is an infrastructure governance engine that scans Kubernetes manifests, Terraform configurations, and cloud
> L61: |**MCP for Claude / Cursor**|`valqore mcp`|143 governance tools your AI assistant can call|
> L86: - **AI Scan** — one command runs evaluate + drift detection + AI-powered explanation. The AI image includes a fine-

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fd736b7f8ba6` · [字段定义](../../DATASET.md)*
