# djolex999/vir

⭐ 27 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/djolex999/vir) · [官网](https://virwiki.dev) · 个人维护

**把 Claude Code/Codex 会话蒸馏为个人 LLM Wiki 的本地 CLI**

读取 Claude Code 与 Codex 的会话转录，过滤噪声后用 Haiku/Sonnet 混合路由分类与蒸馏，生成带置信度分数的 markdown 笔记（patterns/gotchas/decisions/tools），沉淀为本地知识库。支持 PDF、网页剪藏、外部应用笔记多源汇入；嵌入检索（Ollama 可选）供 vir query 问答，并提供 MCP server 供编码 agent 会话中查询过往决策。笔记经 lint/dedupe/review 人工审核后可经确认同步进 CLAUDE.md。需 Node 22.15+ 读取压缩的 Codex 会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取并回溯蒸馏历史会话转录，输出纯 markdown 笔记（本地优先，无服务器/账号）
- Haiku/Sonnet 混合路由与置信度过滤，vir run --dry-run 提供成本预估
- MCP server 暴露知识库，vir sync-claude 经确认写回 CLAUDE.md/AGENTS.md
- vir connect 从≥3次会话中提取重复教训为规则，逐条确认后入库

## 适用场景

- 把过往数月的编码会话历史变成可查询的知识库
- 让 Claude Code/Codex 在会话中查参考过的决策而不重试
- 审阅并确认 AI 提炼的规则后同步进项目提示词文件

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L96: Vir reads your agents' session transcripts, filters out the noise, classifies
> L109: `vir query "<question>"` searches it and synthesizes an answer. An MCP server
> L46: npm install -g @djolex999/vir-cli

## 星数曲线

```mermaid
xychart-beta
    title "djolex999/vir 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 21 --> 28
    line [22, 23, 24, 25, 26, 27, 27]
```

2026-12-04 22 → 2027-01-02 27（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e3497b1417e5` · [字段定义](../../DATASET.md)*
