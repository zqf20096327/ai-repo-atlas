# google/cybernetic-agent-governance-engine

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/google/cybernetic-agent-governance-engine) · 组织维护

**AI agent 工具调用的运行时治理控制面：策略放行或拒绝并出凭证**

CAGE 是置于 AI agent 与其实际可执行动作之间的运行时控制面：每次工具调用、支出与执行动作都经过确定性策略管道，输出 ALLOW/DENY/DEFER/REQUIRE_APPROVAL，并写入哈希链签名、防篡改的凭证。核心机制包括单次使用非对称签名路由封印、状态存储中原子提交的预算与安全硬阈值（默认无模型参与）、可独立工具校验的证据流，以及对 Microsoft ACS、AAIF、OSCAL、Lula 等既有策略格式的编译接入。以 Docker Compose 部署的参考架构提供，非托管服务；finance 域为 production，healthcare/physical_ai 为 stub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次使用签名路由封印：仅所有治理阶段通过后才签发执行授权
- 预算与安全硬限在状态存储中原子校验，默认路径无模型参与
- 哈希链证据流可被独立校验工具离线复验（verifier 不依赖 src/）
- 多种既有策略格式（ACS/AAIF/OSCAL/Lula）编译到同一执行产物

## 适用场景

- 为执行高风险动作的 agent 增加强制策略审批与拒绝凭证
- 需要外部可验证的 agent 治理审计证据流
- 在不更换 agent 框架或模型供应商的前提下接入治理控制面

## 场景标签

`网络安全` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A runtime control plane that sits between an AI agent and the things it can actually do. Every tool call, spend, and
> L5: CAGE is domain-agnostic infrastructure. It makes no assumptions about what your agent does, and it does not require 
> L76: |**1. Kernel**|`src/gateway/`|Domain- and vendor-neutral enforcement. It may not import a domain plugin, an integra

## 星数曲线

```mermaid
xychart-beta
    title "google/cybernetic-agent-governance-engine 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 36 --> 63
    line [38, 44, 46, 45, 47, 49, 51, 52, 53, 56, 55, 56, 58, 59, 61, 60, 60]
```

2026-11-07 38 → 2026-12-08 60（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `577671e1cbee` · [字段定义](../../DATASET.md)*
