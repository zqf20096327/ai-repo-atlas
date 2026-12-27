# google/cybernetic-agent-governance-engine

⭐ 77 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/google/cybernetic-agent-governance-engine) · 组织维护

**给 AI Agent 的运行时治理控制平面：工具调用全部过策略门并留签名凭证**

CAGE 是部署在 AI Agent 与其可执行操作之间的运行时控制平面：每次工具调用、支出与执行动作都经过确定性策略管道（FTRA→STPA→OPA→consensus→CBF 等七层），输出 ALLOW/DENY/DEFER 决定并写入哈希链的防篡改凭证。默认各层确定性、无需模型参与，预算与安全屏障在状态存储中原子提交。策略格式可复用已有规范（Microsoft ACS、OSCAL、AAIF、Lula），内核不依赖任何 LLM 客户端。市场数据与执行通道为模拟件，非托管服务；finance 域标记为 production，healthcare 与 physical_ai 域为 stub。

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

- 工具调用经确定性策略管道裁决并生成哈希链签名凭证
- 支持复用 Microsoft ACS、OSCAL、AAIF、Lula 等既有策略格式
- 决策证据流可用独立验证工具重放校验（proof/ 不依赖 src/）
- 内核与领域插件分层，默认拒绝（deny by default）

## 适用场景

- 为执行高风险操作的 Agent 添加预算上限与人工审批关卡
- 对 Agent 的每次工具调用与拒绝记录做外部可验证的审计
- 按监管区域（US_FED/EU_ECB/APAC_MAS）配置合规策略

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: A runtime control plane that sits between an AI agent and the things it can actually do. Every tool call, spend, and
> L76: |**1. Kernel**|`src/gateway/`|Domain- and vendor-neutral enforcement. It may not import a domain plugin, an integra
> L108: By default every tier is deterministic and needs no model. `consensus` escalates an action at or above its thresho

## 星数曲线

```mermaid
xychart-beta
    title "google/cybernetic-agent-governance-engine 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 54 --> 79
    line [56, 58, 59, 61, 60, 61, 62, 65, 66, 68, 72, 76, 77, 77]
```

2026-11-28 56 → 2026-12-27 77（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d71dbbd6a95e` · [字段定义](../../DATASET.md)*
