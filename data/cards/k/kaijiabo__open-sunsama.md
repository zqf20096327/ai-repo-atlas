# kaijiabo/open-sunsama

⭐ 251 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/kaijiabo/open-sunsama) · [官网](https://opensunsama.com) · 个人维护

**开源日计划器：看板+时间块+AI agent 可控的 MCP 接口**

开源的每日计划与时间块工具，提供按日组织的看板、拖拽时间块、专注计时器、任务滚动与 Google/Outlook/iCloud 双向日历同步。内置 51 个标注工具的 MCP 服务器（hosted 与本地两种形态）与完整 REST API，AI 助手（Claude、ChatGPT、Cursor 等）可经 OAuth 2.1 一键连接读取与操作任务；也可用 API key 经本地 stdio 服务器接入。支持 Docker 自托管与 Bun 源码运行，提供 Web、桌面（Tauri）与早期移动端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 51 个 MCP 工具，覆盖任务、时间块、想法板、子任务与资料管理
- OAuth 2.1 + PKCE 托管连接器，Claude/ChatGPT 一键接入无需 API key
- 完整 REST API，JWT 或带权限范围的 API key 认证
- Web/桌面（macOS、Windows、Linux）/移动端多端覆盖

## 适用场景

- 每天用看板和时间块安排并执行工作计划
- 让 Claude/ChatGPT 等 agent 代为创建、排期和清理任务
- 自托管在自有服务器上管理个人/团队计划数据

## 场景标签

 · 领域:生产力/日程任务管理

## 证据(README 行号)

> L7: The open-source daily planner and time-blocking alternative to Sunsama, Motion, and Akiflow.
> L8: **AI native:** control it from any agent, including **Claude**, **ChatGPT**, Cursor, Claude Code, or any MCP client,
> L26: - **🗓️ Sunsama-style daily planning.** A kanban board of days, drag-and-drop time blocking, focus mode with a timer

## 星数曲线

```mermaid
xychart-beta
    title "kaijiabo/open-sunsama 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 201 --> 253
    line [205, 206, 207, 211, 213, 215, 216, 219, 221, 224, 227, 229, 230, 231, 235, 236, 238, 240, 242, 248, 249, 249]
```

2026-12-04 205 → 2027-01-02 249（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f9a169be7462` · [字段定义](../../DATASET.md)*
