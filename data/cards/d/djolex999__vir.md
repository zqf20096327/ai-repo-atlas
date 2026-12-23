# djolex999/vir

⭐ 25 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/djolex999/vir) · [官网](https://virwiki.dev) · 个人维护

**从 coding agent 会话记录自动蒸馏个人 LLM Wiki 知识库**

以 npm 包形式分发的 CLI 工具：读取 Claude Code / Codex 会话记录（`~/.claude/projects/`、`~/.codex/sessions/`），先结构性过滤 subagent/sidechain 等噪音转录，再经模型分类与蒸馏，生成类型化的 markdown 笔记（patterns、gotchas、decisions、tools）。笔记落入用户自有文件夹，支持 Obsidian 侧边栏插件、frontmatter 与 wikilink；提供 `vir query` 检索、MCP server 供 agent 会话中查询、`vir sync-claude` 经用户确认后写回 CLAUDE.md。附带置信度过滤、lint/dedupe、成本预估（`--dry-run`、`vir cost`）等质量控制；需模型 API（可经 ChatGPT 计划走 `codex exec`）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Claude Code 与 Codex 会话记录，追溯性蒸馏为 markdown 笔记（410/1386 转录为作者数据）
- MCP server 暴露知识库，`vir sync-claude` 经确认写回 CLAUDE.md / AGENTS.md
- 嵌入式向量检索（Ollama 可选，TF-IDF 回退）与 `vir query` 问答
- 置信度评分、审计、lint/dedupe、逐条确认等质量控制层

## 适用场景

- 把数月 coding agent 会话沉淀为可检索的项目知识库
- 让 Claude Code/Codex 会话中查过往决策而不重复探索
- 把反复出现的经验固化为 CLAUDE.md 规则（逐条确认）
- 在 Obsidian 图谱中浏览跨会话的主题与项目页面

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L99: `vir query "<question>"` searches it and synthesizes an answer. An MCP server
> L101: past decisions instead of rediscovering them. `vir sync-claude` feeds the best
> L102: notes back into your CLAUDE.md files, and into AGENTS.md files that already

## 星数曲线

```mermaid
xychart-beta
    title "djolex999/vir 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-23"]
    y-axis "stars" 19 --> 26
    line [20, 21, 22, 23, 24, 25, 25]
```

2026-11-24 20 → 2026-12-23 25（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fb6f002876da` · [字段定义](../../DATASET.md)*
