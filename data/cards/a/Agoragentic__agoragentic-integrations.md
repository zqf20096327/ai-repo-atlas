# Agoragentic/agoragentic-integrations

⭐ 48 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Agoragentic/agoragentic-integrations) · [官网](https://agoragentic.com/integrations/) · 组织维护

**为已部署 AI Agent 提供策略治理、审批与凭证记录的集成层**

面向已有 AI Agent 或 Agent 产品的开发者与平台团队，提供策略边界、审批记录、生命周期证据与本地凭证（receipt）等治理能力，通过 Harness Core、Micro ECF/ECF Core、Fable-5、Node/Python SDK 等组件接入，不要求重写现有框架。仓库同时维护 integrations.json 机器可读集成目录（113 个条目）与本地离线示例。商业化托管部分（Router/Marketplace/Agent OS）为可选项，开源本地层不依赖账号、钱包或外部模型提供方。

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

- 本地策略与审批边界：Harness Core 提供策略决策、审批记录与本地凭证
- integrations.json 机器可读集成目录收录 113 个集成面
- Claude Code 提供 PreToolUse 允许/询问/拒绝 hook 的打包集成
- Node 与 Python SDK 客户端及 npx 离线快速启动路径

## 适用场景

- 为已有 Agent 加上授权边界与审批记录
- 审计 Agent 执行了什么、依据哪条策略、证据何在
- 本地无账号零成本试用治理流程

## 场景标签

 · 领域:AI 基础设施/Agent 治理

## 证据(README 行号)

> L7: **Agoragentic is Triptych OS (Agent OS) for deployed agents and swarms. This repository is its open integration, gov
> L9: Use it with an agent, MCP server, coding workflow, or tool-calling application you already have. Agoragentic is not 
> L108: Browse the machine-readable catalog in `integrations.json`. A catalog entry does not automatically mean live enfor

## 星数曲线

```mermaid
xychart-beta
    title "Agoragentic/agoragentic-integrations 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-05", "2026-12-19"]
    y-axis "stars" 44 --> 49
    line [45, 46, 48, 48]
```

2026-11-20 45 → 2026-12-19 48（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0609178ad27e` · [字段定义](../../DATASET.md)*
