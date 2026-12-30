# aws-samples/sample-agentcore-enterprise-platform

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/aws-samples/sample-agentcore-enterprise-platform) · 组织维护

**在 AWS Bedrock AgentCore 上部署生产级 AI agent 平台基线**

基于 AWS CDK/Terraform 的开源模块化加速器，为企业在 Amazon Bedrock AgentCore 上搭建受治理的 agent 运行平台：提供 Runtime、Gateway、Identity、Memory、可观测性等栈，支持 Strands Agents、LangGraph、Claude Agent SDK 等框架，含 VPC 隔离、KMS、Cedar 策略、Bedrock Guardrails 等安全控制。通过 platform.yaml 与 profile 声明式设计，deploy.sh 完成 design→build→verify 流程，附本地 Dashboard。面向需要为企业客户定制安全基线的平台团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式 platform.yaml 与 6 种预设 profile（greenfield/migration/multi-agent/platform-team/security-focused/production）
- design→build→verify 三阶段部署流程与 doctor 预检
- 安全控制：VPC 隔离、KMS、CloudTrail、Cedar 策略、Bedrock Guardrails
- 本地 EBA Console 含 X-Ray 服务地图与 Playground

## 适用场景

- 为企业搭建多 agent 共享平台基础设施
- 将现有容器迁移到 AgentCore Runtime
- 以 workshop 方式引导团队完成平台搭建

## 场景标签

 · 领域:云计算/Agent 基础设施

## 证据(README 行号)

> L21: - **An AI platform for production agents:** AgentCore Runtime, Gateway, Identity, Memory, and observability.
> L22: - **Your choice of agent framework:** use Strands Agents, LangGraph, Claude Agent SDK, without rebuilding the infra
> L35: |**Build**|Stand up the platform and every use case in the design with one command.|`./scripts/deploy.sh build`|Bui

## 星数曲线

```mermaid
xychart-beta
    title "aws-samples/sample-agentcore-enterprise-platform 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-23", "2026-12-27", "2026-12-30"]
    y-axis "stars" 27 --> 30
    line [28, 29, 28, 29, 29]
```

2026-12-01 28 → 2026-12-30 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c5ddeb49ec47` · [字段定义](../../DATASET.md)*
