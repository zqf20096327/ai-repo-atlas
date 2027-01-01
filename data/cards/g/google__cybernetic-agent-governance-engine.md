# google/cybernetic-agent-governance-engine

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/google/cybernetic-agent-governance-engine) · 组织维护

**AI Agent 动作治理运行时：策略管道裁决每次工具调用**

作为运行时控制平面部署在 AI Agent 与其实际可执行动作之间：每次工具调用、支出与物理动作都经过确定性策略管道裁决（ALLOW/DENY/DEFER/REQUIRE_APPROVAL），并写入哈希链签名凭证。机制包括单次使用非对称签名路由 seal、原子预算/安全屏障（无模型参与）、可被独立工具验证的证据流、以及将既有策略规范（ACS/AAIF/OSCAL/Lula）编译为执行工件。默认全确定性、无需调用模型；finance 域为 production 成熟度，healthcare 与 physical_ai 为 stub。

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

- 确定性策略管道裁决每个工具调用并生成哈希链签名凭证
- 单次使用签名路由 seal，所有治理阶段通过后才允许执行
- 支持导入 ACS/AAIF/OSCAL/Lula 等既有策略规范
- 证据流可由独立验证器以穷举模型检验机器验证

## 适用场景

- 为执行高风险动作的 Agent 加预算与安全硬限制
- 对 Agent 拒绝与放行决策做可验证的审计取证
- 高风险动作升级人工审批并记录强制理由

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A runtime control plane that sits between an AI agent and the things it can actually do. Every tool call, spend, and
> L5: CAGE is domain-agnostic infrastructure. It makes no assumptions about what your agent does, and it does not require 

## 星数曲线

```mermaid
xychart-beta
    title "google/cybernetic-agent-governance-engine 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 56 --> 83
    line [58, 59, 61, 60, 61, 62, 65, 66, 68, 72, 76, 77, 79, 80, 81]
```

2026-12-02 58 → 2027-01-01 81（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `054b6826a7e1` · [字段定义](../../DATASET.md)*
