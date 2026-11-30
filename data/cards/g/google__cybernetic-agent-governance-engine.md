# google/cybernetic-agent-governance-engine

⭐ 58 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/google/cybernetic-agent-governance-engine) · 组织维护

**给 AI agent 做运行时治理的控制平面：裁决每个工具调用并出具签收凭证**

位于 AI agent 与其实际可执行操作之间的运行时控制平面：每次工具调用、支出与执行动作经过确定性策略管线裁决（ALLOW/DENY/DEFER/REQUIRE_APPROVAL），并以哈希链、防篡改形式写入签收凭证。领域无关，不要求特定 agent 框架、模型提供商或云；策略层可摄入 Microsoft ACS、Linux Foundation AAIF、OSCAL 等既有格式并编译为统一执行产物。核心管线默认不含模型调用，LLM 评审为可选项。金融域标记为 production，健康与物理 AI 域为 stub（强制姿势下拒绝启动）。以源码与 Docker Compose 分发，非托管服务。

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

- 确定性策略管线裁决每次工具调用/支出/执行，默认拒绝
- 哈希链防篡改签收凭证，可由独立工具验证
- 摄入 Microsoft ACS、AAIF、OSCAL 等策略格式统一编译
- 离线一致性验证器不依赖仓库 src/，由形式模型机器验证

## 适用场景

- 为会执行高风险动作的 agent 设置预算与安全硬限制
- 对 agent 动作生成可外部核验的审计证据链
- 高风险动作转入人工审批队列并强制填写理由

## 场景标签

 · 领域:AI agent 治理/安全基础设施

## 证据(README 行号)

> L3: A runtime control plane that sits between an AI agent and the things it can actually do. Every tool call, spend, and
> L5: CAGE is domain-agnostic infrastructure. It makes no assumptions about what your agent does, and it does not require 
> L76: |**1. Kernel**|`src/gateway/`|Domain- and vendor-neutral enforcement. It may not import a domain plugin, an integra

## 星数曲线

```mermaid
xychart-beta
    title "google/cybernetic-agent-governance-engine 星数(近 17 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 36 --> 60
    line [39, 42, 43, 38, 44, 46, 45, 47, 49, 51, 52, 53, 56, 55, 56, 58, 58]
```

2026-10-27 39 → 2026-11-30 58（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `875151be599a` · [字段定义](../../DATASET.md)*
