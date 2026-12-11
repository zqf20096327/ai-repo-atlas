# tommy0103/obelisk

⭐ 992 · JavaScript · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/tommy0103/obelisk) · [官网](https://obelisk.antinomie.org) · 个人维护 · 中文 README

**把本地 coding-agent 会话历史索引进 SQLite，供 agent 查询、供人浏览**

Obelisk 将多个本地 coding-agent 工具的会话、子代理、工具调用与工作流记录统一投影到一个 SQLite 库（FTS5 全文检索），并监听各 provider 目录保持更新。面向两类使用者：agent 通过 CLI 与 skill 用 JS 查询自身历史并给出回答；人类通过 Electron 桌面应用浏览会话、管理 memory 文件、查看使用统计与周报卡片。需 Node.js 22.13+，桌面应用提供 macOS/Linux 预构建包，桌面运行期间 CLI 只读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个 provider 的会话历史统一索引到单一 SQLite，支持增量重建
- agent skill 让 coding agent 用 search()/sql() 等 JS 查询自身历史
- memory 层：agent 提议 markdown 结论文件，经用户批准后注册并在后续会话召回
- Electron 桌面应用提供会话浏览、热力图、token 图表与周报卡片

## 适用场景

- 让 agent 回答“上次这个 bug 改了哪些文件、为什么”这类历史问题
- 统计一段时间内各项目的会话与 token 使用情况
- 把值得保留的检索结论存为 memory 供未来会话复用
- 浏览多个 agent 工具的会话记录与工具调用明细

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: Obelisk indexes your local coding-agent history into one SQLite database and
> L15: - **Agents** — the `obelisk` CLI plus an agent skill that teaches coding agents
> L18: - **Humans** — an Electron desktop app to browse sessions, manage memories,

## 星数曲线

```mermaid
xychart-beta
    title "tommy0103/obelisk 星数(近 19 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 914 --> 999
    line [921, 922, 928, 947, 950, 954, 955, 957, 967, 970, 971, 972, 974, 975, 981, 984, 985, 992, 992]
```

2026-11-12 921 → 2026-12-11 992（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `23eb93f11b33` · [字段定义](../../DATASET.md)*
