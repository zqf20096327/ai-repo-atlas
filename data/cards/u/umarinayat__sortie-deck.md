# umarinayat/sortie-deck

⭐ 5 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/umarinayat/sortie-deck) · 个人维护

**浏览器中的多 Agent 指挥台：对话、串联编排与定时运行**

本地运行的 AI Agent 编排面板：在浏览器页面中与各 Agent 对话，用带箭头的 Flows 串联多个 Agent 并支持 Ask me 审批门与失败回退轮次，还能按计划定时启动 Agent 或流程。Agent 可选择运行在 Claude Code 子代理、Codex CLI、本地模型（Ollama 等）或任意 OpenAI 风格 API 上，可混合编排；Claude 用户还可在桌面应用内以面板形式使用。API 密钥存于本地 keys.env，服务器仅监听 127.0.0.1。需 Node.js 20+，并要求至少一种 Agent 运行环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Flows 可视化串联多个 Agent，支持审批门与失败回退轮次
- 每 Agent 可选运行环境：Claude Code、Codex CLI、本地模型或 OpenAI 风格 API
- 按日期/小时定时启动 Agent 或流程
- 扫描本机本地模型应用并列出可用模型，页面内创建 Agent

## 适用场景

- 把 PM、开发、QA、PR 审查组成一条自动化开发流程
- 每个工作日早晨定时起草站会纪要
- 在不暴露订阅令牌的前提下用本地模型混合编排 Agent
- 为自运营产品批量生成社媒帖文与商店优化建议

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: A command deck for your AI agents. Chat with each agent, chain them into flows and run them on a schedule, all from 
> L23: - **Flows.** Connect agents with arrows so each hands its work to the next: PM drafts the ticket, the developer bui

## 星数曲线

```mermaid
xychart-beta
    title "umarinayat/sortie-deck 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-05 5 → 2026-12-10 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a8c992531e43` · [字段定义](../../DATASET.md)*
