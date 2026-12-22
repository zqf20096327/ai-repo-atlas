# suwonleee/llmwiki

⭐ 19 · TypeScript · Apache-2.0 · 推送 2026-10-31 · [GitHub](https://github.com/suwonleee/llmwiki) · 个人维护

**为编程 agent 维护本地项目 wiki 并生成遗忘曲线测验的工具**

llmwiki 将 coding agent 的会话内容沉淀为 docs/wiki/ 下的 Markdown wiki，供 Claude Code、Codex、OpenCode 在后续会话中检索上下文。提供 /wiki-save、/wiki-deep、/wiki-ask、/wiki-quiz 等命令，其中 wiki-quiz 按遗忘曲线对用户已做的决策生成每日测验。存储与检索在本地用 Bun 和 SQLite 运行，wiki 采用 Open Knowledge Format v0.2，写入仅在用户显式请求时发生；需 Git、Bun 1.2.21+ 与至少一个 coding agent，更新为手动操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 会话自动沉淀为 Markdown wiki（OKF v0.2，git 管理可移植）
- /wiki-quiz 按遗忘曲线生成每日决策测验
- 自动 hooks 检索上下文并注入规则，失效/过期/争议规则不注入
- 本地存储与检索（Bun + SQLite），每项目需 llmwiki init 显式启用

## 适用场景

- 让 coding agent 在后续会话中自动携带项目决策上下文
- 用每日测验巩固自己对项目技术决策的记忆
- 以 Markdown 形式在团队内共享项目知识

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L9: llmwiki turns coding sessions into a wiki in `docs/wiki/`. Claude Code, Codex and OpenCode can share it, retrieve re
> L14: - **Stay in control:** each project is off until `llmwiki init`; storage and search run locally with Bun and SQLite
> L18: You need Git, Bun **1.2.21 or newer**, and one coding agent. No build or runtime dependency install.

## 星数曲线

```mermaid
xychart-beta
    title "suwonleee/llmwiki 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-05", "2026-12-22"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-23 18 → 2026-12-22 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8c13d3adb632` · [字段定义](../../DATASET.md)*
