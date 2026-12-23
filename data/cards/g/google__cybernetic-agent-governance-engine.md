# google/cybernetic-agent-governance-engine

⭐ 76 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/google/cybernetic-agent-governance-engine) · 组织维护

**为 AI Agent 提供 Agent 与工具调用之间的运行时治理控制面**

CAGE 是一个部署在 Agent 与其可执行动作之间的运行时控制面：每次工具调用、支出与执行动作都经过确定性策略管线放行或拒绝，并以签名、防篡改的凭证形式记录决策。核心机制包括单一使用的不对称签名路由 seal、哈希链证据流、无模型参与的算术硬限制、可独立验证的轨迹合规检查，以及默认拒绝的域插件架构。项目自述为参考架构，安全与金融相关组件为模拟 fixture，不提供密钥托管之外的商业化能力，且非 Google 官方支持产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性策略管线放行/拒绝动作并写入防篡改签名凭证
- 拒绝与放行同入哈希链证据流，轨迹可由独立工具离线验证
- 默认拒绝（deny-by-default）内核，通过域插件接入不同领域
- 支持多种现有策略规范（Microsoft ACS、OSCAL、AAIF、Lula）编译为统一执行工件

## 适用场景

- 为执行高风险动作的 Agent 引入策略门控与硬性预算/安全上限
- 为 Agent 决策建立可离线复核的合规证据链
- 以插件方式为新领域接入治理策略而无需修改内核

## 场景标签

 · 领域:AI Agent 治理/安全基础设施

## 证据(README 行号)

> L3: A runtime control plane that sits between an AI agent and the things it can actually do. Every tool call, spend, and
> L5: CAGE is domain-agnostic infrastructure. It makes no assumptions about what your agent does, and it does not require 
> L76: |**1. Kernel**|`src/gateway/`|Domain- and vendor-neutral enforcement. It may not import a domain plugin, an integra

## 星数曲线

```mermaid
xychart-beta
    title "google/cybernetic-agent-governance-engine 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 53 --> 78
    line [56, 55, 56, 58, 59, 61, 60, 61, 62, 65, 66, 68, 72, 76, 76]
```

2026-11-24 56 → 2026-12-23 76（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e08f6ee6ee53` · [字段定义](../../DATASET.md)*
