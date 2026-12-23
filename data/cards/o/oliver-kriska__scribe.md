# oliver-kriska/scribe

⭐ 73 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/oliver-kriska/scribe) · [官网](https://getscribe.dev/) · 个人维护

**面向开发者的 LLM 自动维护个人知识库 CLI**

单一二进制 CLI，通过 cron 持续从 git 仓库、ccrider 索引的 coding-agent 会话、iMessage 书签和本地文件中抽取可复用知识，编译为结构化 wiki，并由 qmd 提供语义检索。知识库为纯 markdown 的私有 git 仓库，供 Claude Code/Codex/Amp 在会话前查询。LLM 调用统一走 llm: 配置块，默认 Anthropic Claude，可一行切换为本地 Ollama。安装提供 Homebrew、shell 脚本与源码构建（需 Go 与 C 工具链）。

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

- cron 全自动维护：抽取、链接、去重、冲突消解、每周 Dream 整合
- Claude Code/Codex/Amp 三端注入 KB 查询指令，跨项目共享上下文
- 支持全本地 Ollama 路径（qwen3/gemma4/gemma3），零 API 成本
- 知识库为纯 markdown git 仓库，Obsidian/ripgrep 等工具可直接使用

## 适用场景

- 让 coding agent 跨会话记住已评估和已否决的技术选型
- 跨项目沉淀 bug 修复与代码模式，避免重复踩坑
- 把发给自己的链接自动归档进可检索的知识库

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: `scribe` is a single-binary CLI that creates and maintains a personal, LLM-written knowledge base. It continuously e
> L13: **1. Claude Code, Codex CLI *and* Amp become *context-aware* across sessions.** `scribe init` writes a block into `

## 星数曲线

```mermaid
xychart-beta
    title "oliver-kriska/scribe 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-23"]
    y-axis "stars" 68 --> 74
    line [69, 70, 71, 72, 73, 73]
```

2026-11-24 69 → 2026-12-23 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `d396fcca7125` · [字段定义](../../DATASET.md)*
