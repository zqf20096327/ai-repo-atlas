# pytorch/ci-infra

⭐ 20 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/pytorch/ci-infra) · 组织维护

**PyTorch CI 基础设施的 Terraform 配置与文档入口**

托管 PyTorch 项目 CI 基础设施的 Terraform 配置，覆盖基于 Lambda 的 EC2 实例自动伸缩器，为 pytorch/pytorch 仓库驱动 GitHub Actions 自托管 runner。README 汇总了分散在各仓库的文档入口：test-infra 组件、AWS runner Terraform 模块、合作伙伴贡献 runner 的指南、Datadog 监控配置、CI 工作组与多云工作组信息、各 runner 平台（AMD ROCm/Intel XPU/Windows/macOS/IBM s390x 等）联系人清单，以及 HUD 与 CI/CD 安全原则的链接。无独立安装说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PyTorch CI 的 Lambda + EC2 自动伸缩 Terraform 配置
- 为 GitHub Actions 自托管 runner 提供基础设施
- 各硬件平台 CI runner 的联系人清单与工作组文档入口

## 适用场景

- 为 PyTorch CI 提供或运维自托管 GitHub runner
- 了解 PyTorch CI/CD 基础设施的组织与文档分布
- 加入 CI 工作组或多云工作组参与基础设施维护

## 场景标签

 · 领域:开发运维/CI 基础设施

## 证据(README 行号)

> L3: The PyTorch ci-infra repo contains the terraform configuration for the PyTorch
> L9: project. It powers GitHub Actions self-hosted runners from the PyTorch
> L18: The PyTorch test-infra project is collection of infrastructure components that are supporting the PyTorch CI/CD sys

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/ci-infra 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-23 20 → 2026-12-22 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fd0b895442a1` · [字段定义](../../DATASET.md)*
