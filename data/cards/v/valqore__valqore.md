# valqore/valqore

⭐ 1,550 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/valqore/valqore) · [官网](https://www.valqore.io) · 组织维护

**扫描 K8s/Terraform/云资源的 AI 基础设施治理引擎**

以 0-100 评分与 PASS/BLOCK 判定输出结果的治理引擎，扫描 Kubernetes manifest、Terraform 配置与云资源。内置 1,432 条规则、19 个合规包（含 OWASP Agentic、EU AI Act、HIPAA 等），覆盖安全、成本、碳排与 AI 治理。确定性核心免密钥运行；AI 功能（离线模型、聊天解释、agent 治理）需单独许可镜像。提供 CLI/Docker、Helm 准入控制、VS Code/Freelens 扩展与 MCP 共五种运行面。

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

- 1,432 条规则与 19 个合规包，扫描输出评分与 PASS/BLOCK 判定
- agent-audit/agent-gate 对 AI agent 舰队打分并拦截变更，可导出 OSCAL
- GreenOps 内建：77 个云区域碳强度数据、碳预算与 GPU 排放追踪
- 镜像经 cosign 签名并附 SPDX SBOM，提供验证命令

## 适用场景

- CI 流水线中在合并前拦截安全/成本/碳排不合规的部署清单
- 审计集群中已运行的 AI agent 的治理姿态并出具审计证据包
- AI/ML 工作负载上线前按 EU AI Act 等门禁把关
- PR 阶段设成本门禁，超预算即退出非零码

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: Valqore is an infrastructure governance engine that scans Kubernetes manifests, Terraform configurations, and cloud
> L86: - **AI Scan** — one command runs evaluate + drift detection + AI-powered explanation. The AI image includes a fine-
> L93: The only requirement is Docker (Linux, macOS, or Windows). **No key, no signup** for the

## 星数曲线

```mermaid
xychart-beta
    title "valqore/valqore 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1549 --> 1567
    line [1566, 1562, 1560, 1558, 1556, 1554, 1556, 1555, 1554, 1553, 1551, 1550, 1550]
```

2026-11-27 1,566 → 2026-12-26 1,550（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3885a8485821` · [字段定义](../../DATASET.md)*
