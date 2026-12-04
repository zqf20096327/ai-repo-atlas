# tommy0103/obelisk

⭐ 981 · JavaScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/tommy0103/obelisk) · [官网](https://obelisk.antinomie.org) · 个人维护 · 中文 README

**把多个编码 agent 的历史会话索引成可查询数据库**

Obelisk 将本地 13 种编码 agent（Claude Code、Codex、Devin 等）的会话、消息、工具调用、subagent 记录索引进一个 SQLite 库，通过 FTS5 全文检索，供两类受众使用：agent 侧提供 CLI 与技能，agent 编写 JS 查询并用自己的历史回答问题；人类侧提供 Electron 桌面应用浏览会话、管理记忆文件、查看 token 统计与周报卡片。支持每周/月 recap 卡片生成、markdown 记忆注册与召回、被取代历史的 inactive 行保留。需 Node.js 22.13+，CLI 零运行时 npm 依赖。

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

- 13 种 provider 会话统一投影到共享 SQLite schema，FTS5 全文检索
- agent 侧技能让 agent 编写 JS 查询并生成 `search()`/`sql()` 查询
- 记忆层：agent 提议 markdown 记忆文件，批准后经 `obelisk --attune` 注册
- Electron 桌面应用提供会话浏览、活动热力图与可分享 recap 卡片

## 适用场景

- 在 agent 会话中用 `/obelisk` 询问上次某 bug 改了哪些文件及原因
- 查找某文件最近被哪些 sessions 反复修改
- 找出最近失败的 tool calls 及其所属任务
- 生成可分享的每周/每月工作 recap 卡片

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: Obelisk indexes your local coding-agent history into one SQLite database and
> L14: - **Agents** — the `obelisk` CLI plus an agent skill that teaches coding agents
> L17: - **Humans** — an Electron desktop app to browse sessions, manage memories,

## 星数曲线

```mermaid
xychart-beta
    title "tommy0103/obelisk 星数(近 21 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 667 --> 1009
    line [750, 849, 695, 906, 916, 919, 921, 922, 928, 947, 950, 954, 955, 957, 967, 970, 971, 972, 974, 975, 981]
```

2026-11-01 750 → 2026-12-04 981（+231）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c7838742b5c1` · [字段定义](../../DATASET.md)*
