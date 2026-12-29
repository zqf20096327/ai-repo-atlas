# praxis-proxy/policy

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/praxis-proxy/policy) · 组织维护

**面向 agent 流量的策略执行引擎：决定谁能调用什么**

以 Rust crate 形式发布的策略执行运行时，作为 agent 与其调用能力（工具、提示、资源、推理服务、HTTP 端点）之间的确定性 reference monitor。每次调用按统一序列执行：解析身份、校验参数、评估策略、转换结果、事后检查；委托链、人工审批、Session Taint 与决策日志嵌入同一序列。支持 JWT/OIDC/API key 等身份验证，授权策略可用 Cedar、CEL、OPA/Rego、APL 表达。需要 Rust 1.92+，API 在 minor 版本间可能变动。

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

- 覆盖 MCP 工具/提示/资源与 llm: 推理路由的统一策略执行
- 支持 Cedar、CEL、OPA/Rego 等多种授权策略语言
- OAuth RFC 8693 委托链与 OIDC CIBA 人工审批
- 签名、哈希链式 OCSF 决策审计日志

## 适用场景

- 为 MCP 工具调用加身份感知的访问控制
- 在模型调用前注入用户有权使用的 provider 凭证
- 按会话做 PII 读取后的外发阻断与字段脱敏
- 对每次 agent 调用生成可审计的签名决策记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: A policy enforcement runtime covering both standard policy use cases as well as AI inference and agents. It decides
> L14: Agent traffic passes through PPE, which reads verified identity from an IdP and labels from a session store, applie

## 星数曲线

```mermaid
xychart-beta
    title "praxis-proxy/policy 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-16", "2026-12-28", "2026-12-29"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-11-30 25 → 2026-12-29 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0f7fdbbcb6d8` · [字段定义](../../DATASET.md)*
