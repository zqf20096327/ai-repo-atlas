# InditexTech/kumoss

⭐ 164 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/InditexTech/kumoss) · [官网](https://opensource.inditex.com/en/projects/kumoss/) · 组织维护

**帮开发者用自然语言生成合规 Terraform/OpenTofu PR 的平台工程助手**

面向平台工程、DevOps/SRE 与开发团队的 day-2 基础设施助手：把自然语言请求转为通过 Terraform/OpenTofu plan 验证的 HCL 代码与拉取请求，过程中读取实际部署状态修正漂移、支持导入控制台创建的资源，并用 Rego/OPA 策略在应用前做合规审计。高风险或违规变更锁定会话等待管理员批准。通过 Docker Compose 快速启动本地全栈，模型与身份提供方外部配置，支持任何 LiteLLM 兼容模型与 OIDC 提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言→plan 验证通过的 Terraform/OpenTofu 拉取请求
- OPA/Rego 策略合规检查与人工审批闸门
- 漂移检测与修正纳入同一拉取请求
- 任何 LiteLLM 支持的模型均可外接，含自托管模型

## 适用场景

- 开发者一句话自助创建和维护基础设施，无需 IaC 专业背景
- 平台团队把架构与安全标准固化为每个请求都执行的护栏
- 持续修正云上实际状态与代码仓库之间的漂移
- 对基础设施变更做合规审计与成本预估报告

## 场景标签

`代码生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: AI assistant that helps developers manage day-two infrastructure through plain-language requests.
> L29: Kumoss turns **natural-language requests into reviewed, compliant Infrastructure as Code (IaC)**. Platform engineer
> L71: |**Model**|—|Any LiteLLM-supported model, including self-hosted ones, with web search included;|

## 星数曲线

```mermaid
xychart-beta
    title "InditexTech/kumoss 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-24"]
    y-axis "stars" 153 --> 165
    line [154, 156, 155, 156, 161, 162, 163, 164, 164]
```

2026-11-25 154 → 2026-12-24 164（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `39e25c87d204` · [字段定义](../../DATASET.md)*
