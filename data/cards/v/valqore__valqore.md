# valqore/valqore

⭐ 1,554 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/valqore/valqore) · [官网](https://www.valqore.io) · 组织维护

**扫描 K8s/Terraform/云资源的治理引擎，输出评分与放行裁决**

以规则引擎形式对 Kubernetes 清单、Terraform 配置和云资源做治理扫描，内置 1,432 条规则与 19 个合规包（安全、成本、碳排、AI 治理等），返回 0-100 评分与 PASS/BLOCK 类裁决。以 Docker 镜像分发，无需配置；核心引擎免费且令牌无关，AI 扫描与对话功能需授权镜像并提供离线模型。还提供 Helm 准入控制、VS Code/Freelens 扩展及 MCP 接口。面向 DevOps、平台与合规团队。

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

- 1,432 条内置规则、19 个合规包（含 EU AI Act、OWASP Agentic 等）
- agent-audit/agent-gate 对 AI agent 变更做治理评分与拦截
- GreenOps：77 个云区域的电网碳强度数据与碳预算
- 镜像经 cosign 签名并附 SPDX SBOM

## 适用场景

- 在 CI 流水线里对部署清单做安全与成本门禁
- 审计集群中已运行的 AI agent 的治理状态
- 给 Terraform 变更设成本与爆炸半径上限
- 导出 HIPAA/SOC2 等合规证据包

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
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1528 --> 1848
    line [1822, 1602, 1569, 1568, 1567, 1566, 1562, 1560, 1558, 1556, 1554, 1556, 1555, 1554]
```

2026-11-18 1,822 → 2026-12-17 1,554（-268）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `70f04218ba71` · [字段定义](../../DATASET.md)*
