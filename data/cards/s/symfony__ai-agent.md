# symfony/ai-agent

⭐ 36 · PHP · MIT · 推送 2026-12-31 · [GitHub](https://github.com/symfony/ai-agent) · [官网](https://symfony.com/packages/ai-agent) · 组织维护

**PHP 构建 AI Agent 应用的 Symfony 组件框架**

Symfony AI 的 Agent 组件，构建在 Platform 与 Store 组件之上，用于创建能与用户交互、执行任务、管理工作流的 AI agent。通过安装对应的 bridge 包接入工具（搜索、文件系统、MCP、网页抓取等 17 种）与消息存储后端（Redis、MongoDB、Doctrine、Cloudflare 等 10 种）。以 composer 包形式安装，声明为实验性功能，不受 Symfony 向后兼容承诺覆盖；本仓库为只读子树拆分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 构建 AI agent 的 PHP 框架组件，基于 Platform 与 Store 组件
- 17 种工具 bridge 包（Brave Search、MCP、Tavily、Firecrawl 等）
- 10 种消息存储 bridge（Redis、MongoDB、Doctrine、Cloudflare 等）
- 通过 composer 安装，主仓库 symfony/ai 接受 issue 与 PR

## 适用场景

- 用 PHP/Symfony 构建可与用户对话并执行任务的 agent
- 为 agent 接入搜索、网页抓取、MCP 等外部工具
- 将 agent 会话持久化到 Redis/MongoDB 等消息存储

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Agent component provides a framework for building AI agents that, sits on top of the Platform and Store componen
> L4: allowing you to create agents that can interact with users, perform tasks, and manage workflows.
> L19: To use a specific tool, install the corresponding bridge package:

## 星数曲线

```mermaid
xychart-beta
    title "symfony/ai-agent 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-04 36 → 2027-01-02 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `06ed596d1f4f` · [字段定义](../../DATASET.md)*
