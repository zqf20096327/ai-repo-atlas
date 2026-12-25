# infrahouse/terraform-aws-openclaw

⭐ 20 · HCL · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/infrahouse/terraform-aws-openclaw) · [官网](https://infrahouse.github.io/terraform-aws-openclaw) · 组织维护

**在 AWS 上一键部署 OpenClaw AI agent 网关的 Terraform 模块**

该仓库是 Terraform 模块（非独立应用），通过 module 调用在 AWS 上部署 OpenClaw AI agent 网关：EC2 实例置于 ALB 之后，以 Cognito 做用户认证（支持 MFA），EFS 提供实例替换后的配置与数据持久化，API 密钥存于 KMS 加密的 Secrets Manager。LLM 提供方默认走 AWS Bedrock（IAM 认证、无需 API key），可选配置 Anthropic/OpenAI API 密钥或本地安装 Ollama 推理；README 给出各参数量模型对应的 EC2 实例内存与月成本表。要求 Terraform >= 1.5 与 AWS provider ~> 6.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ALB + Cognito 认证（可选 MFA）替代共享网关 token
- 多 LLM 提供方：Bedrock（默认）、Anthropic、OpenAI、Ollama 本地推理
- EFS 持久化与深合并配置：Terraform 管基础设施，UI 改动保留
- CloudWatch 日志 365 天保留、Systemd 加固、Secrets Manager 存密钥

## 适用场景

- 为团队部署带统一登录认证的 OpenClaw agent 网关
- 在 AWS 上以 Bedrock IAM 认证方式接入 LLM，避免管理 API key
- 需要实例替换后配置仍保留的 OpenClaw 部署
- 用 Terraform 声明式管理 OpenClaw 的 AWS 基础设施

## 场景标签

 · 领域:云基础设施/IaC

## 证据(README 行号)

> L14: Deploys OpenClaw AI agent gateway on AWS
> L22: - ALB with ACM certificate and Cognito-based authentication
> L116: |terraform|>= 1.5|

## 星数曲线

```mermaid
xychart-beta
    title "infrahouse/terraform-aws-openclaw 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e3e242e32305` · [字段定义](../../DATASET.md)*
