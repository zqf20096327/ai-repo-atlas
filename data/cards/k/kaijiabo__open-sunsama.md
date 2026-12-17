# kaijiabo/open-sunsama

⭐ 229 · TypeScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/kaijiabo/open-sunsama) · [官网](https://opensunsama.com) · 个人维护

**开源每日计划与时间块规划工具，可由 AI 助手经 MCP 控制**

受 Sunsama 启发的开源每日规划应用：日看板、拖拽时间块、专注计时器、任务滚动、Google/Outlook/iCloud 双向日历同步、Trello 风格想法板与命令面板。提供托管云与 Docker 自托管两种方式，并内置 51 个工具的 MCP 服务器（OAuth 2.1 + PKCE 托管连接器与本地 stdio 服务器）、REST API（JWT/scoped key）。桌面端经 Tauri 打包，移动端处于早期阶段；自托管者目前使用 Web 应用。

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

- 51 个带读写/破坏性标注的 MCP 工具，覆盖任务、时间块、想法板、子任务
- OAuth 2.1 + PKCE 托管连接器，Claude/ChatGPT 一键接入，无需 API key
- Web、macOS/Windows/Linux 桌面端与 REST API（8 个 scope）
- Docker Compose 自托管（PostgreSQL、Redis、API、Web）

## 适用场景

- 在 Claude/ChatGPT 中对话式创建任务、排优先级并规划时间块
- 自托管规划工具，将任务数据留在自己的服务器上
- 在日历上拖拽时间块并用专注计时器跟踪实际用时

## 场景标签

 · 领域:效率工具/个人计划管理

## 证据(README 行号)

> L8: **AI native:** control it from any agent, including **Claude**, **ChatGPT**, Cursor, Claude Code, or any MCP client,
> L23: Most planners are closed boxes that your AI assistant can't see into. Open Sunsama is built to be driven by AI as m
> L179: 51 tools, available through the hosted connector and the local server:

## 星数曲线

```mermaid
xychart-beta
    title "kaijiabo/open-sunsama 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 169 --> 232
    line [174, 177, 179, 182, 184, 187, 190, 191, 193, 194, 196, 200, 204, 205, 206, 207, 211, 213, 215, 216, 219, 221, 224, 227]
```

2026-11-18 174 → 2026-12-17 227（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fb3a56dc8c1f` · [字段定义](../../DATASET.md)*
