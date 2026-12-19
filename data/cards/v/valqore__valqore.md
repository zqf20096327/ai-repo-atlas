# valqore/valqore

⭐ 1,554 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/valqore/valqore) · [官网](https://www.valqore.io) · 组织维护

**给 DevOps 团队扫描云与 K8s 配置的治理引擎**

基础设施治理引擎：扫描 Kubernetes manifests、Terraform 配置与云资源，返回 0-100 分数与 PASS/BLOCK 裁决。内置 1,432 条规则、19 个合规模包（含 EU AI Act、OWASP Agentic 等），覆盖安全、成本、碳排与 AI 治理。核心确定性引擎免 key 免费，AI 功能（离线模型解释、对话）需单独许可镜像。提供 CLI/Docker、Helm 准入控制、VS Code/Freelens 扩展及 MCP 接口五种运行方式，仅依赖 Docker。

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

- 1,432 条内置规则与 19 个合规模包，扫描返回分数与 PASS/BLOCK 裁决
- 五种运行面：Docker CLI、K8s 准入控制（8 个 ValidatingAdmissionPolicy）、VS Code/Freelens 扩展、MCP
- agent-audit/agent-gate 对 AI agent 治理姿态打分并拦截超爆半径的变更
- GreenOps 内置：77 个云区域碳强度数据、碳预算与 GPU 碳排追踪

## 适用场景

- 在 CI/PR 中做安全、成本与合规的门禁检查
- 审计集群里已运行的 AI agent 的治理姿态并导出 OSCAL 证据
- AI/ML 工作负载上线前做推广门禁与 EU AI Act 合规检查
- 按区域碳强度估算并优化工作负载碳排放

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: Valqore is an infrastructure governance engine that scans Kubernetes manifests, Terraform configurations, and cloud
> L86: - **AI Scan** — one command runs evaluate + drift detection + AI-powered explanation. The AI image includes a fine-
> L93: The only requirement is Docker (Linux, macOS, or Windows). **No key, no signup** for the

## 星数曲线

```mermaid
xychart-beta
    title "valqore/valqore 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 1550 --> 1606
    line [1602, 1569, 1568, 1567, 1566, 1562, 1560, 1558, 1556, 1554, 1556, 1555, 1554, 1554]
```

2026-11-20 1,602 → 2026-12-19 1,554（-48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6e41c43ba7aa` · [字段定义](../../DATASET.md)*
