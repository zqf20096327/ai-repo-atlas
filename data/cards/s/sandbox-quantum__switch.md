# sandbox-quantum/switch

⭐ 5,534 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/sandbox-quantum/switch) · [官网](https://www.switchagents.ai) · 组织维护

**团队聊天软件中的自托管多智能体协作编排平台**

Switch 将 Slack、Teams、Discord、Telegram、Mattermost 的频道变为人类与 AI 智能体共享上下文的协作空间。它不自带模型或智能体，而是接入用户已有的 Claude Code、Codex、Cursor、OpenCode 等 agent，并为其配置角色、指令与连接器（GitHub、Jira、Notion、Google Workspace、Datadog 等）。通过 Switch Console 桌面应用在本地或 Switch Cloud 运行，支持权限控制、成本报表，文档通过 MCP 服务器提供。许可为 Apache 2.0 + Commons Clause。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入用户已有的 Claude Code、Codex、Cursor、OpenCode 等智能体，不自带模型
- 支持 Slack、Teams、Discord、Telegram、Mattermost 五种聊天平台
- 为每个智能体配置角色、指令与连接器（GitHub、Jira、Notion 等）
- 自托管或使用 Switch Cloud，文档经 MCP 服务器提供

## 适用场景

- 在团队频道中与编程智能体协作完成功能开发
- 让分诊智能体处理 bug 报告并自动归档到 Jira/Notion
- 值班告警由智能体按流程复现、修复并写入知识库

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: More than a single AI bot you ask questions to: Switch turns each channel into a room where your team and everyone'
> L110: - ❌ **Not an agent provider**. Switch ships no agents and no models. You keep Claude Code, Codex, Antigravity, Cur
> L3: **Open-source AI teammates, with any agent and any model, working alongside your team in Slack, Teams, Discord, Tele

## 星数曲线

```mermaid
xychart-beta
    title "sandbox-quantum/switch 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4750 --> 5605
    line [4821, 4865, 4895, 4908, 4958, 5041, 5093, 5128, 5161, 5213, 5243, 5302, 5316, 5325, 5330, 5345, 5363, 5370, 5433, 5452, 5463, 5469, 5476, 5485, 5508, 5525, 5534]
```

2026-11-27 4,821 → 2026-12-26 5,534（+713）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `762b3ad47da4` · [字段定义](../../DATASET.md)*
