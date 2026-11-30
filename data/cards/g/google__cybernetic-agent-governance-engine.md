# google/cybernetic-agent-governance-engine

⭐ 58 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/google/cybernetic-agent-governance-engine) · 组织维护

**AI agent 工具调用的运行时治理控制面：判定放行或拒绝并留痕**

CAGE 是位于 AI agent 与其可执行动作之间的运行时控制面，每个工具调用、支出与执行动作经过确定性策略管线，输出 ALLOW/DENY/DEFER/REQUIRE_APPROVAL 决定，并写入签名、防篡改的收据。采用分层架构：领域无关的 kernel 拥有强制机制，领域插件（finance 为 production，healthcare 与 physical_ai 为 stub）声明动作与阈值；支持接入 ACS、AAIF、OSCAL、Lula 等既有策略格式。默认全部层级确定性运行、不调用模型，LLM critics 为可选。按 README 声明，非 Google 官方支持产品，市场数据与 broker 执行为模拟，密钥托管与签名部分为真实实现。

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

- 每个工具调用经过确定性策略管线，输出决定并写入哈希链签名收据
- 预算与安全屏障在状态存储中原子提交，路径中不含模型调用
- 支持 ACS、AAIF、OSCAL 1.1.x、Lula 等既有策略格式编译为同一强制工件
- GOVERNANCE_TRACE 事件流可由独立验证器离线回放校验

## 适用场景

- 为执行敏感动作（交易、执行器控制）的 agent 加运行时强制管控
- 需要对 agent 决定做防篡改审计留痕的合规场景
- 用独立工具核验治理声明的可验证性需求

## 场景标签

`Agent 框架` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3: A runtime control plane that sits between an AI agent and the things it can actually do. Every tool call, spend, and
> L5: CAGE is domain-agnostic infrastructure. It makes no assumptions about what your agent does, and it does not require 
> L44: For the full walkthrough, including live OPA policy refusals (`CTRL_OPA_005`) and switching domains, see `docs/QUIC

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a944e8742480` · [字段定义](../../DATASET.md)*
