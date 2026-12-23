# praxis-proxy/policy

⭐ 27 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/praxis-proxy/policy) · 组织维护

**给 agent 流量做策略执行：决定谁能调用哪个工具、数据去向**

Rust 编写的策略执行运行时，作为 agent 与其调用能力（工具、提示、资源、推理提供方、HTTP 端点）之间的确定性引用监控器。每次调用按固定序列执行：解析身份、校验参数、评估策略、转换结果、后置检查，结合 IdP 验证身份、会话信息流标签与委派链做允许/拒绝判定，并支持人工审批、字段脱敏、跨调用 Session Taint、限流与签名审计日志。以 crates.io 库发布，需 Rust 1.92+，API 在 0.x 阶段可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 覆盖 MCP 工具/提示/资源、llm: 推理路由与 HTTP 路由的策略执行
- 身份验证支持 JWT/JWKS/OIDC/DPoP、API key、Kubernetes TokenReview、RFC 8693 委派链
- 策略引擎可插拔 Cedar、CEL、OPA/Rego 等 Authorization 后端，主机可注册自定义插件
- 内嵌 Limitador 限流与签名、哈希链式 OCSF 审计记录，提供 FIPS 构建配置

## 适用场景

- 给 MCP 工具调用加身份感知的访问控制、脱敏与人工审批
- 按调用者授权在路由后注入对应的 LLM provider 凭据
- 对 agent 会话做数据外流阻断（Session Taint）与决策留痕
- 对企业内 agent 流量做限流与 fail-closed 外部元数据判定

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: A policy enforcement runtime covering both standard policy use cases as well as AI inference and agents. It decides
> L18: PPE is a deterministic reference monitor between an agent and every capability it invokes: tools, prompts, resource

## 星数曲线

```mermaid
xychart-beta
    title "praxis-proxy/policy 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-16", "2026-12-23"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-24 25 → 2026-12-23 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4b685d9f5b31` · [字段定义](../../DATASET.md)*
