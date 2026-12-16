# kaijiabo/open-sunsama

⭐ 227 · TypeScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/kaijiabo/open-sunsama) · [官网](https://opensunsama.com) · 个人维护

**开源日规划/时间块工具，可由 AI 助手经 MCP 驱动**

开源的每日规划与时间块管理工具，提供按日组织的看板、拖拽时间块、专注计时器、任务滚动、⌘K 命令面板，并与 Google Calendar、Outlook、iCloud 双向同步。AI 接入方式：暴露 47 个带注解工具的 MCP server（托管版 OAuth 2.1 一键连接，本地版 stdio/API key），Claude、ChatGPT、Cursor、Claude Code 等 MCP 客户端可读取日程、创建任务、安排时间块；另提供完整 REST API（JWT/作用域密钥）。支持 Docker 自托管与云端托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 47 个带 read-only/destructive 注解的 MCP 工具，覆盖任务、时间块、想法板、子任务
- OAuth 2.1 + PKCE 托管连接器，粘贴一个 URL 即可在 Claude/ChatGPT 中启用
- 完整 REST API，JWT 或 8 类作用域 API key 认证
- Web、桌面（macOS/Windows/Linux）与移动端多形态，Docker 自托管

## 适用场景

- 让 Claude/ChatGPT 读取日程并代为创建任务、安排深度工作时间段
- 自托管规划工具，把任务数据保留在自己的服务器上
- 用看板加时间块方式做每日优先级规划与专注计时
- 远程团队跨时区协作时间块安排

## 场景标签

 · 领域:生产力/个人任务与日程管理

## 证据(README 行号)

> L7: The open-source daily planner and time-blocking alternative to Sunsama, Motion, and Akiflow.
> L26: - **🗓️ Sunsama-style daily planning.** A kanban board of days, drag-and-drop time blocking, focus mode with a timer
> L27: - **🔓 Open source and self-hostable.** Run it on your own server, read every line, and extend it through a full RES

## 星数曲线

```mermaid
xychart-beta
    title "kaijiabo/open-sunsama 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 168 --> 229
    line [173, 174, 177, 179, 182, 184, 187, 190, 191, 193, 194, 196, 200, 204, 205, 206, 207, 211, 213, 215, 216, 219, 221, 224]
```

2026-11-17 173 → 2026-12-16 224（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ee6ff4aa5c9f` · [字段定义](../../DATASET.md)*
