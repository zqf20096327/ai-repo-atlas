# cncf/k8s-ai-conformance

⭐ 332 · Go · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/cncf/k8s-ai-conformance) · 组织维护

**为 Kubernetes 平台运行 AI 负载提供一致性认证标准**

CNCF 下的 Kubernetes AI Conformance 项目，定义 Kubernetes 平台可靠运行 AI/ML 负载所需的能力基线，覆盖训练、推理、Agent 负载三类场景。认证流程要求平台先通过基础 Kubernetes 一致性认证，再提交检查清单 YAML、公开证据及（v1.37 起推荐的）自动化测试产物，由 CNCF 审核后授予，证书一年有效、按产品与配置分别认证。面向 Kubernetes 平台供应商与社区贡献者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定义 AI/ML 负载在 Kubernetes 平台上的可移植性能力基线
- v1.37 起支持自动化测试与人工声明的混合验证方式
- 按 Kubernetes 版本提供一致性检查清单（1.35/1.36/1.37）
- 证书一年有效，按产品与配置分别认证

## 适用场景

- Kubernetes 平台供应商提交 AI 一致性认证
- 社区参与制定 AI 负载一致性测试与需求
- 为 AI 工具生态提供可测试的平台基线

## 场景标签

 · 领域:云原生/Kubernetes 基础设施

## 证据(README 行号)

> L18: The Kubernetes AI Conformance Program defines the capabilities a Kubernetes platform needs to reliably run AI and m
> L87: |**Testing**|Help develop automated conformance tests in kubernetes-sigs/ai-conformance|

## 星数曲线

```mermaid
xychart-beta
    title "cncf/k8s-ai-conformance 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-25"]
    y-axis "stars" 326 --> 333
    line [327, 328, 329, 330, 331, 332, 332]
```

2026-11-26 327 → 2026-12-25 332（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b33520e9fbdc` · [字段定义](../../DATASET.md)*
