# khang99kl/infisical

⭐ 157 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/khang99kl/infisical) · [官网](https://khang99kl.github.io/infisical/) · 个人维护

**开源密钥/证书/身份管理平台：为工程团队统一管理凭证**

Infisical 自述为面向 secrets、证书与身份的开源平台，供需要统一凭证治理与内部 PKI 自动化的工程团队使用。README 描述的机制包括：加密密钥同步至 CI/CD runner 与 Kubernetes 集群、X.509 证书生命周期管理与 TLS 轮换、范围化的机器访问控制并记录审计日志。支持自托管运行；安装方式为 git clone 源码仓库，随后通过 python -m infisical 命令列出密钥。许可证为 MIT；另有 Telegram 群内的免费 beta 渠道说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 开源 secrets、证书与身份管理平台，MIT 许可
- 加密密钥同步到 CI/CD runner 与 Kubernetes 集群
- X.509 证书生命周期管理与 TLS 自动轮换
- 范围化机器访问控制与审计日志

## 适用场景

- 自托管统一管理团队的密钥与运行时变量
- 向 CI/CD 流水线和 Kubernetes 集群分发加密的 secrets
- 自动化内部 TLS 证书签发与轮换

## 场景标签

 · 领域:DevOps/安全基础设施

## 证据(README 行号)

> L7: **Open-source platform for secrets, certificates and identity**
> L18: Engineering teams seeking unified credential governance and internal PKI automation often adopt community-driven, s

## 星数曲线

```mermaid
xychart-beta
    title "khang99kl/infisical 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 155 --> 158
    line [156, 157, 157]
```

2026-12-26 156 → 2026-12-28 157（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 low · 依据 README sha `3b51f9c72d69` · [字段定义](../../DATASET.md)*
