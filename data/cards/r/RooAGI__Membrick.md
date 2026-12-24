# RooAGI/Membrick

⭐ 597 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/RooAGI/Membrick) · [官网](https://rooagi.github.io/Membrick/) · 组织维护

**为 AI 编码 agent 提供跨会话持久化、可判时效的项目记忆层**

本地优先的 agent 记忆层：把项目中的会话、决策、文档、代码存入 .membrick/memory/ 本地存储，检索时按 supersession 机制将当前有效证据排在被取代内容之前，并检测矛盾、过期声明与术语漂移。搜索为关键词加实体与图信号，无嵌入模型与向量库。提供 MCP 工具、CLI、Python/Rust API、本地 HTTP 服务与只读仪表盘；同一记忆可被 Claude Code、Codex、Gemini CLI 等 8 个 agent 共享。安装用 cargo install，另发布于 crates.io/npm/PyPI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- supersession 检索：区分当前有效答案与历史版本
- 8 个 agent 共享同一本地项目记忆存储，数据不出本机
- 无嵌入/向量库的关键词+实体+图检索，附本地仪表盘
- 提供 MCP 工具、CLI、Python/Rust API 与 HTTP 服务

## 适用场景

- 让编码 agent 跨会话记住项目决策的最新有效版本
- 多个 agent 工具之间共享同一份项目记忆
- 在本地检查和审计 agent 记忆内容

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: # Membrick: persistent memory for AI coding agents
> L24: Membrick is open-source, local-first **AI agent memory** for Claude Code,
> L82: `membrick install` also installs 20 skills (`.claude/skills/`,

## 星数曲线

```mermaid
xychart-beta
    title "RooAGI/Membrick 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 655
    line [11, 61, 88, 115, 143, 177, 242, 291, 353, 366, 398, 449, 459, 461, 465, 471, 475, 478, 493, 529, 550, 578, 594, 595, 597]
```

2026-11-25 11 → 2026-12-24 597（+586）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9224d5f54040` · [字段定义](../../DATASET.md)*
