# oliver-kriska/scribe

⭐ 73 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/oliver-kriska/scribe) · [官网](https://getscribe.dev/) · 个人维护

**个人知识库 CLI：自动从代码仓库与编码会话提取知识生成 LLM wiki**

单二进制 Go CLI，通过 cron 定时从 git 仓库、ccrider 索引的编码代理会话、iMessage 书签和本地文件提取知识，编译为带 wikilink 的 markdown wiki，由 qmd 提供语义检索。写入 CLAUDE.md/AGENTS.md 使 Claude Code、Codex CLI、Amp 在回答前先查 KB。LLM 步骤经顶层 llm: 块解析，默认 Anthropic Claude，一行 yaml 可切换为本地 Ollama 全离线运行。KB 是纯 markdown git 仓库，支持 Homebrew/shell/源码安装，源码需 Go≥1.26 与 C 工具链。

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

- 从 git 提交、编码会话、iMessage 书签多源自动提取知识
- 写入 CLAUDE.md/AGENTS.md/amp AGENTS.md 使代理会话跨项目感知上下文
- 全套 cron 任务：自动提交、会话挖掘、lint、去重、冲突消解、每周 Dream 整理
- KB 为纯 markdown git 仓库，可切换本地 Ollama 离线运行

## 适用场景

- 让 Claude Code/Codex 记住跨会话的决策与已否决的工具
- 在多个代码仓库间复用已解决的 bug 修复与模式
- 把发给自己的链接自动归档进可检索知识库

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: `scribe` is a single-binary CLI that creates and maintains a personal, LLM-written knowledge base. It continuously e
> L9: Your KB is a private git repo you own. `scribe init` scaffolds it from embedded templates; you pick the KB name, dom

## 星数曲线

```mermaid
xychart-beta
    title "oliver-kriska/scribe 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-26"]
    y-axis "stars" 68 --> 74
    line [69, 70, 71, 72, 73, 73]
```

2026-11-27 69 → 2026-12-26 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `7d1283966175` · [字段定义](../../DATASET.md)*
