# kuaifan/dootask

⭐ 5,667 · PHP · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/kuaifan/dootask) · [官网](https://www.dootask.com) · 组织维护

**开源自托管团队协作与 AI 员工工作台**

DooTask 是一个基于 Laravel 13（Swoole/PHP 8.4）、Vue 3 与 Electron 构建的开源自托管团队工作台（AGPL-3.0），将任务、聊天、文档与 AI 员工集中于一处。核心功能包括看板、甘特图、加密即时通讯、协同文档/脑图/流程图，以及按成员或部门隔离权限、继承请求者数据权限的 AI 员工（含个人记忆、定时例行任务与文档编辑 diff 审查），并支持个人访问令牌与 MCP 调用应用商店内的应用。核心功能通过 Docker Compose 免费自托管，桌面/移动客户端与企业支持经由官网提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 权限隔离的 AI 员工：继承请求者数据权限，含个人记忆与定时例行任务
- AI 文档编辑的内联 diff 审查
- MCP 与个人访问令牌（dtp_）调用应用商店内安装的应用
- 单套 Docker Compose 部署（php/nginx/redis/mariadb/appstore 五容器）

## 适用场景

- 团队用看板与甘特图管理项目任务
- 私有化部署统一的聊天、文档与任务协作平台
- 给部门配置可继承权限的 AI 员工做晨报、周稿等例行工作

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: DooTask is an open-source, self-hosted team workspace (AGPL-3.0) built with Laravel 13 (Swoole / PHP 8.4), Vue 3 (T
> L16: - **Permission-Isolated AI Employees**: Scoped by member or department while strictly inheriting the requester's da
> L19: > Core features are open source and free to self-host with Docker. Enterprise support and desktop/mobile clients ar

## 星数曲线

```mermaid
xychart-beta
    title "kuaifan/dootask 星数(近 8 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5645 --> 5669
    line [5647, 5652, 5654, 5655, 5656, 5665, 5667, 5667]
```

2026-12-24 5,647 → 2027-01-02 5,667（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fa7472a35f7e` · [字段定义](../../DATASET.md)*
