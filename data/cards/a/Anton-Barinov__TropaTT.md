# Anton-Barinov/TropaTT

⭐ 30 · PHP · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Anton-Barinov/TropaTT) · [官网](https://tropatt.com) · 个人维护 · 中文 README

**自托管 PHP/MySQL 一体化 CRM 与工作平台，面向 AI agent 协作**

基于 PHP 8.1+ 与 MySQL/MariaDB 的自托管开源（AGPL-3.0）工作平台，将 CRM、任务与项目（Kanban/Gantt）、日历、团队聊天、知识库 wiki、客户门户、计费与电商网关整合在单一应用中。内置 MCP 服务器暴露 747 个工具与 9 个资源（默认 63 工具 core 档），共享 REST API 权限体系，支持多步任务编排、跨会话持久记忆、乐观并发控制与 spec 驱动开发。可运行在共享主机、VPS 或 Docker；面向自由职业者、小型机构及使用 AI agent 的团队。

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

- 内置 MCP 服务器：747 工具、9 资源，compact 模式宣称最多节省 85% token
- 多步编排（crm_agent_bundle）、持久记忆（crm_agent_memory）与经验沉淀（crm_agent_experience）
- REST API、OpenAPI 3.1、OAuth 2.1 与 A2A Agent Card 发现
- 零运行时 Composer/npm 依赖，cron 调用 web/cron.php，支持共享主机部署

## 适用场景

- 为团队与自主 AI agent 提供统一的任务、CRM 与知识操作后端
- 用一套自托管系统替代多个分散的 CRM/任务/聊天订阅
- 通过 MCP 将 Claude Code、Cursor 等 agent 接入业务数据操作
- 电商多店铺订单与库存同步（可选网关模块）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **TropaTT is a free, self-hosted, open-source CRM and work platform purpose-built for agentic work — an ideal operat
> L90: TropaTT is a free, self-hosted, open-source PHP/MySQL work platform for client projects. It brings CRM, tasks, proj
> L102: - **Ideal for agentic work — agent-native by design.** Every action an autonomous agent needs (planning, task and 

## 星数曲线

```mermaid
xychart-beta
    title "Anton-Barinov/TropaTT 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-19"]
    y-axis "stars" 24 --> 31
    line [25, 26, 27, 28, 29, 30, 30]
```

2026-11-19 25 → 2026-12-19 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `672f47ea4ad8` · [字段定义](../../DATASET.md)*
