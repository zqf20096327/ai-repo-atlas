# Anton-Barinov/TropaTT

⭐ 31 · PHP · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Anton-Barinov/TropaTT) · [官网](https://tropatt.com) · 个人维护 · 中文 README

**自托管 CRM/项目管理平台：为 AI agent 提供工作后端**

基于 PHP 8.1+/MySQL 的自托管工作平台，将 CRM、任务与项目（Kanban/Gantt）、团队聊天、知识库 wiki、客户门户、计费价目与 REST/OpenAPI API 集成于单一应用。面向 agent 的机制包括：内置 MCP 服务器暴露 747 个工具与 9 个资源（默认 core 配置 63 个工具）、多步任务编排、跨会话持久记忆、OAuth 2.1 与 RBAC 权限管控。可通过 Docker 或上传到 PHP/MySQL 共享主机安装，另有浏览器安装器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器：747 个工具、9 个资源，支持 compact 模式降低 token 占用
- 多步任务编排与持久 agent 记忆、经验记录
- REST API 与 MCP 共享同一套 RBAC 权限
- 可选电商网关模块连接 11 个电商平台

## 适用场景

- 团队把 CRM、任务、聊天和知识库合并到一个自托管系统
- 让 Claude Code/Cursor 等 agent 通过 MCP 工具操作项目与 CRM
- 电商商户多店铺订单与库存同步

## 场景标签

`Agent 记忆` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **TropaTT is a free, self-hosted, open-source CRM and work platform purpose-built for agentic work — an ideal operat
> L30: > - **AI & AgentOS Primitives:** Built-in Model Context Protocol (MCP) server (`POST /api/index.php?route=api/v1/mc
> L90: TropaTT is a free, self-hosted, open-source PHP/MySQL work platform for client projects. It brings CRM, tasks, proj

## 星数曲线

```mermaid
xychart-beta
    title "Anton-Barinov/TropaTT 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-30", "2026-12-31"]
    y-axis "stars" 25 --> 32
    line [26, 27, 28, 29, 30, 31, 31]
```

2026-12-02 26 → 2026-12-31 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ac55b544f326` · [字段定义](../../DATASET.md)*
