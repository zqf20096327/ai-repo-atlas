# Dpro-at/Girru

⭐ 1,492 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Dpro-at/Girru) · [官网](https://girru.dev) · 个人维护

**面向个人与团队的本地优先多 Agent 桌面工作区，统一记忆与协作**

自称 Agent OS 的开源桌面应用（macOS/Windows/Linux，Android/iPhone 标注为 roadmap），将多个 AI agent、模型、工具和项目组织进一个共享工作区：本地协调 agent 理解请求、选择上下文、按权限过滤并委派任务。核心机制是本地统一记忆系统，基于 qwen3-embedding:0.6b 嵌入模型做混合检索与知识图谱，README 给出检索速度与命中率测量表。可接 OpenAI/Claude/Gemini 订阅或本地模型；另有 Girru Store 分发应用、扩展与 MCP 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个 agent 按部门/角色组织，共享上下文与权限协作
- 本地记忆系统：qwen3-embedding:0.6b 混合检索 + 知识图谱，版本化与审批机制
- 通过 AGENTS.md 与 MCP memory server 向 Claude Code、Cursor、Copilot 等编码工具提供同一份项目记忆
- Girru Store 分发应用、扩展、MCP 服务器与技能

## 适用场景

- 把客户支持、内容发布等日常任务交给一组按规则协作的 agent
- 在本地模型上运行需要数据不出机器的工作流
- 让多个编码助手共享同一份项目知识与记忆

## 场景标签

`多智能体` `AI 助手` `知识图谱` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L18: An open-source operating system for AI agents—bringing your agents, models, tools, and projects into one workspace.
> L124: Girru brings conversations, knowledge, tasks, tools, and agent roles into a connected workspace. Organise agents i
> L136: Use supported local models alongside connected providers such as OpenAI, Anthropic, and Google. Available connecti

## 星数曲线

```mermaid
xychart-beta
    title "Dpro-at/Girru 星数(近 24 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 1634
    line [100, 102, 105, 71, 77, 78, 79, 92, 100, 107, 108, 110, 112, 113, 114, 115, 119, 120, 122, 124, 943, 1491, 1492, 1492]
```

2026-10-31 100 → 2026-12-05 1,492（+1,392）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `8be39d411a4b` · [字段定义](../../DATASET.md)*
