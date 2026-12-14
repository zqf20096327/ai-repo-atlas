# oliver-kriska/scribe

⭐ 73 · Go · MIT · 推送 2026-12-11 · [GitHub](https://github.com/oliver-kriska/scribe) · [官网](https://getscribe.dev/) · 个人维护

**个人知识库 CLI：从 git/编码会话/iMessage 自动提取并由 LLM 编写 wiki**

单二进制 Go CLI，持续从 git 仓库、ccrider 索引的编码代理会话（Claude Code、Codex CLI 等）、iMessage 自发书签和本地文件中提取可复用知识，编译成带 wikilink 与 YAML frontmatter 的 markdown wiki。知识库为用户自有的私有 git 仓库，由 cron 定时自动提交与维护。LLM 步骤经统一 provider 块配置，默认 Anthropic Claude，可一行切到本地 Ollama。依赖 qmd 做语义检索，通过写入 CLAUDE.md/AGENTS.md 块让编码代理在回答前查询知识库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 git 提交、编码代理会话（经 ccrider FTS5 索引）与 iMessage 书签自动提取知识
- 一套 cron 任务：自动提交、会话挖掘、冲突消解、别名聚类、每周 Dream 整合
- LLM 步骤默认 Claude，一行 yaml 切到本地 Ollama 实现 $0 API 成本离线运行
- 知识库为纯 markdown 的自有 git 仓库，可在 Obsidian/VS Code 中直接使用

## 适用场景

- 让 Claude Code/Codex 会话跨项目共享既往决策与已否决工具的记录
- 在项目 B 复用项目 A 已解决的 bug 修复与模式
- 把发给自己的链接自动收集进可检索的资料库

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: `scribe` is a single-binary CLI that creates and maintains a personal, LLM-written knowledge base. It continuously e
> L9: Your KB is a private git repo you own. `scribe init` scaffolds it from embedded templates; you pick the KB name, dom
> L13: **1. Claude Code, Codex CLI *and* Amp become *context-aware* across sessions.** `scribe init` writes a block into `

## 星数曲线

```mermaid
xychart-beta
    title "oliver-kriska/scribe 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 68 --> 74
    line [69, 70, 71, 72, 73, 73]
```

2026-11-15 69 → 2026-12-14 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `64e962440b71` · [字段定义](../../DATASET.md)*
