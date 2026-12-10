# symfony/ai-agent

⭐ 36 · PHP · MIT · 推送 2026-12-03 · [GitHub](https://github.com/symfony/ai-agent) · [官网](https://symfony.com/packages/ai-agent) · 组织维护

**PHP 库：为 Symfony 生态构建 AI agent 应用**

Symfony AI 的 Agent 组件，是一个构建 AI agent 应用的 PHP 框架层，架设在 Symfony AI 的 Platform 与 Store 组件之上，支持创建能与用户交互、执行任务、管理工作流的 agent。通过独立的 bridge 包接入工具（搜索、文件系统、MCP、爬取等 16 种）与消息存储（Redis、MongoDB、Doctrine 等多种后端）。组件处于实验阶段，不受 Symfony 向后兼容承诺覆盖，仓库为只读 sub-tree split。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Symfony AI Platform 与 Store 组件的 agent 框架
- 16 个工具 bridge 包：Brave Search、MCP、Tavily、Firecrawl 等
- 多种消息存储后端 bridge：Redis、MongoDB、Doctrine、Cloudflare 等
- composer 安装，Symfony 组件化结构

## 适用场景

- 在 Symfony/PHP 项目中构建可执行任务的 AI agent
- 为 agent 接入搜索、抓取、文件系统等外部工具
- 将 agent 对话记录持久化到 Redis/MongoDB 等存储

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Agent component provides a framework for building AI agents that, sits on top of the Platform and Store componen
> L4: allowing you to create agents that can interact with users, perform tasks, and manage workflows.

## 星数曲线

```mermaid
xychart-beta
    title "symfony/ai-agent 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-12-02", "2026-12-10"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-11 35 → 2026-12-10 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0645d79b4da4` · [字段定义](../../DATASET.md)*
