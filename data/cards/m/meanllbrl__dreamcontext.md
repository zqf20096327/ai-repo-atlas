# meanllbrl/dreamcontext

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/meanllbrl/dreamcontext) · 个人维护

**给创始人和团队用 Claude Code 管理项目全流程的上下文记忆层**

一个 Apache-2.0 的 CLI 与桌面应用，把项目知识、产品功能与 PRD、任务与路线图、实时指标存为人类和 agent 都可读的本地 markdown/JSON 文件。核心机制为记忆三段循环：Capture（7 种 hook 与书签自动记录决策）、Sleep（agent 并行把会话蒸馏为知识文件）、Start ready（下次会话预加载全部上下文，零工具调用）。提供团队同步（git-backed、ClickUp/GitHub 后端）、Council 多角色辩论、Whiteboard 协作白板。README 声明处于活跃开发期，v1.0 前 API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 7 种 hook 自动捕获决策、约束与发现（含子 agent 预算化简报）
- Sleep 机制：3 个并行专家把会话蒸馏为人类可读知识文件
- 上下文预加载至会话，零工具调用、本地即时召回不耗 token
- git-backed 团队同步，支持 ClickUp/GitHub 任务后端

## 适用场景

- 让 Claude Code 每次会话都带着完整项目上下文开工
- 让 agent 自动维护团队 PRD、路线图与知识库的时效性
- 通过 Obsidian 知识图谱浏览和审计项目上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9:  dreamcontext is the layer where your project actually lives — structured knowledge,
> L56: - **Capture** — while you work, hooks and bookmarks record what matters — decisions, constraints, discoveries — wit
> L115: > Requires **Node.js >= 18**. Full support for **Claude Code**; Codex and Antigravity chats run in the desktop app

## 星数曲线

```mermaid
xychart-beta
    title "meanllbrl/dreamcontext 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fd326cdcc792` · [字段定义](../../DATASET.md)*
