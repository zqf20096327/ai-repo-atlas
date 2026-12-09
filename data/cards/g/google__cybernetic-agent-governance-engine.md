# google/cybernetic-agent-governance-engine

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/google/cybernetic-agent-governance-engine) · 组织维护

**AI Agent 的运行时治理控制平面：拦截工具调用并出具签收回执**

CAGE 是一个部署在 Agent 与其可执行动作之间的运行时治理基础设施：每次工具调用、资金支出与执行动作都经过确定性策略管道裁决（ALLOW/DENY/DEFER/REQUIRE_APPROVAL），并以哈希链形式写入防篡改签收回执。预算与安全屏障为算术检查、不依赖模型；裁决痕迹可用独立工具对形式化模型做机器验证。内核与领域插件分离，内置 finance（production）、healthcare/physical_ai（stub）三个领域，策略格式可接入 Microsoft ACS、OSCAL 等。属参考架构，非托管服务，无授权执行权限。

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

- 单次使用、非对称签名的路由封印机制，通过全部治理阶段才发放
- 哈希链证据流记录 ALLOW 与 DENY，独立工具可验证
- 支持多种策略规范（Microsoft ACS、AAIF、OSCAL、Lula）编译到同一执行产物
- 默认全部裁决层为确定性、无需模型调用

## 适用场景

- 为执行真实动作的 Agent 增加预算与安全硬限制
- 对 Agent 的拒绝与放行决策留存可验证的密码学证据
- 将现有合规策略规范接入统一的运行时执行层

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A runtime control plane that sits between an AI agent and the things it can actually do. Every tool call, spend, and
> L5: CAGE is domain-agnostic infrastructure. It makes no assumptions about what your agent does, and it does not require 
> L76: |**1. Kernel**|`src/gateway/`|Domain- and vendor-neutral enforcement. It may not import a domain plugin, an integra

## 星数曲线

```mermaid
xychart-beta
    title "google/cybernetic-agent-governance-engine 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 43 --> 62
    line [44, 46, 45, 47, 49, 51, 52, 53, 56, 55, 56, 58, 59, 61, 60, 60]
```

2026-11-08 44 → 2026-12-09 60（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `7afadf97aa43` · [字段定义](../../DATASET.md)*
