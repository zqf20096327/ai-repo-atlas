# oliver-kriska/scribe

⭐ 73 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/oliver-kriska/scribe) · [官网](https://getscribe.dev/) · 个人维护

**开发者的 LLM 自动维护个人知识库 CLI：从代码与 agent 会话提取经验**

单二进制 Go CLI，持续从 git 仓库、经 ccrider 索引的编码 agent 会话（Claude Code/Codex CLI 等）、iMessage 自发书签和本地文件中抽取可复用知识，编译成带 wikilink 的 markdown wiki，由 qmd 做语义检索索引，cron 定时自动提交与整理。通过 init 向 Claude Code/Codex/Amp 的配置文件写入检索指令，使 agent 跨会话查询先前决策与方案。LLM 步骤经顶层 llm: 配置解析，默认 Anthropic Claude，可一行切换为本地 Ollama。KB 为用户自有的纯 markdown git 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 git 提交、编码 agent 会话（ccrider FTS5 索引）与 iMessage 书签自动抽取知识
- 向 Claude Code/Codex/Amp 写入配置块，实现跨会话、跨项目的上下文感知
- 全套 cron 任务：自动提交、会话挖掘、lint、冲突消解、每周 Dream 整合周期
- llm: 配置一行切换 Anthropic 或本地 Ollama，纯 markdown git 仓库无锁定

## 适用场景

- 让编码 agent 记住跨项目的技术决策与已否决的工具选型
- 自动把调试会话中的根因与修复沉淀为可检索的模式文档
- 把随手发给自己iMessage 的链接变成可检索的稍后读资料

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: `scribe` is a single-binary CLI that creates and maintains a personal, LLM-written knowledge base. It continuously e
> L13: **1. Claude Code, Codex CLI *and* Amp become *context-aware* across sessions.** `scribe init` writes a block into `
> L26: That single prompt turns your KB into working memory for every agent session. Without it, an LLM-written KB is just

## 星数曲线

```mermaid
xychart-beta
    title "oliver-kriska/scribe 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-19"]
    y-axis "stars" 68 --> 74
    line [69, 70, 71, 72, 73, 73]
```

2026-11-20 69 → 2026-12-19 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `0c182720ea9e` · [字段定义](../../DATASET.md)*
