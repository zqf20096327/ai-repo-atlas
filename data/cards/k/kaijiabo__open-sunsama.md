# kaijiabo/open-sunsama

⭐ 211 · TypeScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/kaijiabo/open-sunsama) · [官网](https://opensunsama.com) · 个人维护

**AI 可操控的开源日计划工具：看板、时间块、专注模式**

开源每日计划应用，核心为按日看板、拖拽时间块排程、带计时器的专注模式、任务滚动与想法板；通过 Google/Outlook/iCloud 日历同步、⌘K 命令面板与键盘优先导航组织一天。AI 侧暴露 MCP 服务器（托管端点与本地 stdio，共 47 个带只读/破坏性标注的工具）与 REST API，Claude、ChatGPT 等客户端经 OAuth 2.1 + PKCE 一键连接，无需 API key；本地服务器也可用 API key。支持 Docker 自托管，提供 Web 与桌面（macOS/Windows/Linux）应用及早期移动构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 服务器提供 47 个带只读/破坏性标注的工具，覆盖任务/时间块/想法/子任务
- Claude 与 ChatGPT 一键 OAuth 连接器，一个 URL 无需 API key
- REST API 覆盖全部功能，支持 JWT 与 scoped API key
- Docker Compose 自托管，含 PostgreSQL、Redis、API 与 Web

## 适用场景

- 让 AI 助手读取日程、创建任务并按优先级做时间块排程
- 自托管规划工具并保持数据在自己的服务器上
- 看板+日历+专注计时器的方式安排每天的工作

## 场景标签

 · 领域:效率/个人任务管理

## 证据(README 行号)

> L7: The open-source daily planner for time-blocking, focused work, and seamless AI integration.
> L23: Most planners are closed boxes that your AI assistant can't see into. Open Sunsama is built to be driven by AI as m
> L26: - **🗓️ Sunsama-style daily planning.** A kanban board of days, drag-and-drop time blocking, focus mode with a timer

## 星数曲线

```mermaid
xychart-beta
    title "kaijiabo/open-sunsama 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 151 --> 212
    line [156, 162, 165, 167, 169, 173, 174, 177, 179, 182, 184, 187, 190, 191, 193, 194, 196, 200, 204, 205, 206, 207, 207]
```

2026-11-08 156 → 2026-12-08 207（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a3a7a336febf` · [字段定义](../../DATASET.md)*
