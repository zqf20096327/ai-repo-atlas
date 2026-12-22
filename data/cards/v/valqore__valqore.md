# valqore/valqore

⭐ 1,553 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/valqore/valqore) · [官网](https://www.valqore.io) · 组织维护

**扫描 K8s/Terraform/云资源的治理引擎，返回评分与放行判定**

以 Docker 镜像分发的治理引擎：读取 Kubernetes 清单、Terraform 配置与云资源，按 1,432 条内置规则（组织为 19 个合规包）扫描，输出 0-100 评分与 PASS/BLOCK 判定。核心引擎免费、无需密钥、离线运行；AI 解释与对话功能位于单独的授权镜像中。支持五种运行面：CLI/Docker、K8s admission control（helm 安装，生成 ValidatingAdmissionPolicy）、VS Code 扩展、Freelens 扩展、以及提供 143 个治理工具的 MCP 服务。另含 FinOps 成本门禁、GreenOps 碳核算与 AI agent 治理审计命令。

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

- 1,432 条内置规则与 19 个合规包，覆盖安全、成本、碳排、AI 治理
- 五种运行面：Docker CLI、K8s admission control、VS Code/Freelens 扩展、MCP
- agent-audit 发现并五维评分 AI agent，可导出 OSCAL 证据包
- 镜像多架构（amd64/arm64）并经 Sigstore 签名、附 SPDX SBOM

## 适用场景

- 在 CI 或 PR 阶段对清单/配置做安全、成本与合规检查
- 集群内用 admission policy 阻止不合规工作负载进入
- 审计并门禁 AI agent 的基础设施变更申请
- 跟踪工作负载 CO2e 排放并比较更低碳的云区域

## 场景标签

 · 领域:云基础设施/DevOps 治理

## 证据(README 行号)

> L11: Valqore is an infrastructure governance engine that scans Kubernetes manifests, Terraform configurations, and cloud
> L86: - **AI Scan** — one command runs evaluate + drift detection + AI-powered explanation. The AI image includes a fine-
> L100: |`ghcr.io/valqore/engine:latest`|**Free, public, tokenless**|All 1,432 rules, scoring, drift, billing, compliance,

## 星数曲线

```mermaid
xychart-beta
    title "valqore/valqore 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-22"]
    y-axis "stars" 1552 --> 1569
    line [1568, 1567, 1566, 1562, 1560, 1558, 1556, 1554, 1556, 1555, 1554, 1553]
```

2026-11-23 1,568 → 2026-12-22 1,553（-15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f6dd720afe45` · [字段定义](../../DATASET.md)*
