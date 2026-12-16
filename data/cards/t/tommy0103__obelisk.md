# tommy0103/obelisk

⭐ 1,012 · JavaScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/tommy0103/obelisk) · [官网](https://obelisk.antinomie.org) · 个人维护

**把 coding-agent 会话历史索引成可查询数据库的工具**

Obelisk 将本地多种 coding-agent（Claude Code、Codex、Devin、Kimi Code 等 16 个 provider）的会话历史索引到一个 SQLite 数据库，服务两类使用者：agent 侧通过 CLI 与 agent skill，让 coding agent 编写 JS 查询检索自己的历史会话并生成记忆文件；人类侧提供 Electron 桌面应用浏览会话、管理记忆、查看 token 统计与周报卡片。支持 FTS5 全文检索、增量重建、自定义存储路径（OBELISK_HOME/XDG），桌面应用运行期间 CLI 保持只读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个 coding-agent provider 的会话统一索引到单个 SQLite 数据库
- agent 通过 JS 查询接口（search/sql/messages 等 7 个默认函数）检索自身历史
- FTS5 全文检索覆盖所有索引层，支持 superseded 历史保留
- Electron 桌面应用提供会话浏览、活动热力图与周报卡片

## 适用场景

- 让 coding agent 回答『上次改了哪些文件』这类跨会话问题
- 浏览和检索散落在多个 agent 工具里的本地会话记录
- 把一段时期的 agent 工作生成可分享的周报/月报卡片
- 统计各项目的 token 用量与活动频率

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: Obelisk indexes your local coding-agent history into one SQLite database and
> L15: - **Agents** — the `obelisk` CLI plus an agent skill that teaches coding agents
> L18: - **Humans** — an Electron desktop app to browse sessions, manage memories,

## 星数曲线

```mermaid
xychart-beta
    title "tommy0103/obelisk 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 941 --> 1016
    line [947, 950, 954, 955, 957, 967, 970, 971, 972, 974, 975, 981, 984, 985, 992, 994, 995, 1000, 1002, 1010]
```

2026-11-17 947 → 2026-12-16 1,010（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `335278cab209` · [字段定义](../../DATASET.md)*
