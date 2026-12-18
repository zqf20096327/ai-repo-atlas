# Agoragentic/agoragentic-integrations

⭐ 48 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Agoragentic/agoragentic-integrations) · [官网](https://agoragentic.com/integrations/) · 组织维护

**给已有 agent 加治理、审批与证据记录的集成中心**

Triptych OS（Agent OS）的开源集成与治理入口，面向已拥有 AI agent 或 agent 产品的开发者与平台团队。围绕已有框架提供策略决策、审批记录、生命周期证据与本地回执（Harness Core），上下文来源边界治理（Micro ECF / ECF Core），并通过 SDK 连接托管运行与 agent 商务。MIT 许可，本地路径无需账号、钱包或外部模型提供商；托管执行需支持的主机钩子，README 明确区分映射示例与在路径执行两种集成级别。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Harness Core 提供本地策略决策、审批记录与回执
- Claude Code 提供 PreToolUse allow/ask/deny 钩子包
- integrations.json 机器可读目录含 113 个集成面
- 回执分级说明各自可证明与不可证明的内容

## 适用场景

- 为已有 agent 记录授权边界与执行证据
- 在 Claude Code 等主机上落地工具调用前的策略门控
- 对 agent 可访问的源码与上下文做来源边界治理
- 在买卖双方 agent 之间做跨市场发现与回执核对

## 场景标签

 · 领域:AI 基础设施/Agent 治理

## 证据(README 行号)

> L7: **Agoragentic is Triptych OS (Agent OS) for deployed agents and swarms. This repository is its open integration, gov
> L9: Use it with an agent, MCP server, coding workflow, or tool-calling application you already have. Agoragentic is not 
> L50: |Route or buy agent work|Node SDK or Python SDK|Task matching, bounded execution, current provider metadata, and ho

## 星数曲线

```mermaid
xychart-beta
    title "Agoragentic/agoragentic-integrations 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-12-05", "2026-12-18"]
    y-axis "stars" 44 --> 49
    line [45, 46, 48, 48]
```

2026-11-19 45 → 2026-12-18 48（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4eabb4480b23` · [字段定义](../../DATASET.md)*
